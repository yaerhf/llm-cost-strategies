# Cutting LLM API cost: strategies with equations

This document lists the ways to reduce what an LLM-backed service pays per request, with one equation per strategy. Measure your own service, plug the numbers in, and see which strategies pay and which do not.

It is written for a developer or a coding agent auditing an existing service. Nothing here needs a library: every formula is arithmetic on token counts and prices.

Status: draft. The equations are derived from provider price rules, not validated against real bills. The provider figures were read in December 2026 and will go stale; check them before use.

## At a glance

| # | Strategy | Cuts | Can change the answer? | Pays when |
|---|---|---|---|---|
| 1 | One stable prefix | Input | No | Hit rate beats the write surcharge; always, if writes are free |
| 2 | Keep-alive ping | Input | No | Pings cost less than the misses they prevent |
| 3 | Routed trimmed prefix | Input | Yes | The trimmed prefix stays warm and the router is rarely wrong |
| 4 | Short uncached context | Input | Yes | The short context is under about 5% of the cached one, or the cache is cold |
| 5 | Small model answers the easy share | Input and output | Yes | The easy share is worth more than one small-model call per request |
| 6 | Compress, then expand | Output | Yes | The compressed form is meaningfully shorter and wording is not the product |
| 7 | Thinking level per route | Output | Yes | The route does not need the reasoning |
| 8 | Batch or flex pricing | Both | No | Nobody is waiting for the result |
| 9 | Edits as patches | Output | Rarely | Revisions change a small part of the text |
| 10 | Response reuse | Both | Yes | Requests repeat |
| 11 | Coalescing | Input | Slightly | Several questions share one context |
| 12 | History compaction | Input | Yes | Many turns remain and the cache discount is small |
| 13 | Code instead of a model | Both | No | The step needs no judgement |

## In this repository

- `README.md`: the strategies and their equations.
- [`calculator.html`](calculator.html): an interactive model of strategies 1, 3, 4 and 5 and their combinations. Open it in a browser; it has no dependencies and sends nothing anywhere.
- [`AUDIT.md`](AUDIT.md): instructions you can hand to a coding agent so it audits your service against this document.

## How to use it

1. Collect the measurements in [What to measure](#what-to-measure) from your usage logs.
2. Compute your baseline cost per request.
3. For each strategy, compute its cost and its break-even condition.
4. Combine the strategies that pass, using the rules in [Combining strategies](#combining-strategies). Savings overlap; they do not add.
5. For every strategy that can change the answer, measure the error rate on your own requests before shipping it.

## Notation

Prices are in dollars per token (the listed price per million, divided by 1,000,000).

| Symbol | Meaning |
|---|---|
| `p_in`, `p_cache`, `p_out` | Big model: input price, cached-input price, output price |
| `s_in`, `s_out` | Small model: input price, output price |
| `w` | Cache-write multiplier on input price. 1 when writes are free. |
| `S` | Stable prefix tokens: everything identical across requests, placed first |
| `U` | Volatile tokens per request: user input, timestamps, anything that changes |
| `O` | Output tokens per request, thinking included |
| `V` | Visible output tokens (so `O = V + thinking`) |
| `h` | Cache hit rate on the stable prefix, 0 to 1 |
| `M` | Minimum prompt size for caching to apply |
| `T_min` | Tokens at the end of a request always billed at full price |
| `f` | Share of requests that are easy |
| `e` | Share of handled requests that fail and must be redone on the full path |

## Baseline cost

Cacheable tokens, after the always-uncached tail:

```
K = max(0, S - max(0, T_min - U))
if S + U < M:  h = 0
```

Input cost, then total cost of one request:

```
C_in(S, U, h) = p_in * (S + U - h*K)  +  p_cache * h*K  +  (w - 1) * p_in * (1 - h) * K
C(S, U, O, h) = C_in(S, U, h) + p_out * O
```

The last term of `C_in` is the write surcharge paid on a miss. It vanishes when `w = 1`.

Note which part of your bill is input and which is output before going further. Strategies 1 to 4 act on input only. Strategies 5 to 9 act on output.

## Strategies

### 1. One stable prefix

Put everything that does not change at the start of the prompt, in a fixed order, and everything that changes at the end. This is the only strategy that cannot change the answer.

```
saving = h * K * (p_in - p_cache)  -  (1 - h) * K * (w - 1) * p_in
```

Break-even hit rate:

```
h > (w - 1) / ((w - 1) + (1 - p_cache / p_in))
```

- With free writes (`w = 1`) the break-even is 0: caching never loses.
- With a 1.25x write and a 0.1x read it is about 22%.
- With a 2x write and a 0.1x read it is about 53%.

Common ways to break the prefix without noticing: a timestamp or request ID near the top, unsorted keys in serialized data, a tool list that changes, a different thinking setting.

### 2. Keep-alive ping

Send a small request with the same prefix to stop the cache entry from expiring between real requests.

```
C_ping = C_in(S, U_ping, 1) + p_out * O_ping
pays when:  n * C_ping  <  dh * K * (p_in - p_cache)
```

`n` is the number of pings per real request and `dh` is the hit-rate gain the pings produce.

- Where a cache read renews the entry and the lifetime is fixed, `dh` is predictable.
- Where retention is best-effort, `dh` is unknown until you test it, and a ping that misses costs a full uncached request.
- If real requests arrive more often than the cache lifetime, pings add cost and no benefit.
- Ping only prefixes with an active session, not every prefix you own.

### 3. Routed trimmed prefix

A cheap call reads the request and picks a smaller prefix containing only the context that request needs.

```
R = s_in * (T_r + U) + s_out * O_r
C_routed = R + C(S_r, U, O, h_r) + e * C(S, U, O, h)
```

`T_r` is the router's instruction size, `O_r` its output (a label), `S_r` the trimmed prefix and `h_r` its hit rate.

Wins when:

```
R + C_in(S_r, U, h_r) + e * C(S, U, O, h)  <  C_in(S, U, h)
```

Shortcut when both prefixes are fully warm: the router must remove more than `R / p_cache` tokens.

- Splitting traffic over several prefixes lowers each one's hit rate. Do not assume `h_r = h`.
- If the choice follows from a role, a user action or a field, route in code: `R = 0` and `e = 0`.

### 4. Short uncached context

Send a request with a small context and no caching at all.

```
C_short = p_in * (S_s + U) + p_out * O
beats the cached full context when:  S_s  <  S - h * K * (1 - p_cache / p_in)
```

- With a 95% cache discount and a perfect hit rate this is roughly `S_s < 0.05 * S + T_min`.
- Against a cold cache (`h = 0`) any shorter context wins.
- The cost is predictable, which matters where cache retention is not guaranteed.

### 5. Small model answers the easy share

One call to the small model either answers the request or returns a label that escalates it.

```
C_cascade = f * (s_in * (S_s + U) + s_out * O_s)
          + (1 - f) * (s_in * (S_s + U) + s_out * O_r + C_hard)
          + e * f * C_easy
```

`C_easy` and `C_hard` are the big model's cost on an easy and a hard request, `O_s` the small model's answer length.

Wins when, approximately:

```
f * (1 - e) * C_easy  >  s_in * (S_s + U) + f * s_out * O_s
```

- This is the main strategy for output cost, because the small model's output price is the one being paid.
- Diverted requests no longer warm the big model's cache. Recheck `h` after enabling it.

### 6. Compress, then expand

The big model writes a compressed answer (notes, a structured list). The small model writes it up.

```
saving = p_out * V * (1 - r)  -  (s_in * (r*V + G) + s_out * k * V)
```

`r` is the compressed length as a share of `V`, `G` the style instructions given to the small model, `k` its output multiplier (above 1 if it thinks).

Break-even compression ratio:

```
r  <  (p_out - s_out * k - s_in * G / V) / (p_out + s_in)
```

- Thinking tokens are not compressed. Only `V` shrinks.
- The small model fills gaps with invention. Use it where the content is information, not wording.
- Variant with no second call: if the reader is a program or a structured UI, show the compressed output directly. The saving is `p_out * V * (1 - r)`.

### 7. Thinking level per route

Thinking is billed as output. Lower it on routes that do not need it.

```
saving = p_out * (thinking_before - thinking_after)
```

- On some providers, changing the thinking setting invalidates the cache. Fix one setting per prefix.

### 8. Batch or flex pricing

Work nobody is waiting on can run on a discounted asynchronous tier.

```
saving = q * (1 - b) * C
```

`q` is the share of requests that can wait and `b` the tier's price multiplier, commonly 0.5.

### 9. Edits as patches

For revisions, have the model output only the changed spans.

```
saving = p_out * V * (1 - d)
```

`d` is the changed share of the text plus patch overhead.

### 10. Response reuse

Return a stored answer when a request repeats, exactly or closely.

```
saving = g * C - L
```

`g` is the share of requests served from the store and `L` the lookup cost per request. With similarity matching, add the cost of wrong matches as an error rate.

### 11. Coalescing

Ask `n` questions in one request so the shared context is paid once.

```
saving = (n - 1) * C_in(S, 0, h)
```

- Output cost is unchanged. Latency for the first answer rises.

### 12. History compaction

In a conversation, input grows every turn. Replacing old turns with a summary cuts it, but rewriting history breaks the cached prefix after the edit point.

```
p_eff = h * p_cache + (1 - h) * p_in
pays when:  n * (H - m) * p_eff  >  C_summary + rewarm
```

`H` is the history replaced, `m` the summary size, `n` the turns still to come, and `rewarm` the cost of re-caching what follows the edit point.

- With a large cache discount and a high hit rate, `p_eff` is small and compaction pays slowly. Compact for context limits first, cost second.
- Appending never breaks the prefix. Editing or deleting earlier turns always does.

### 13. Code instead of a model

A fixed rule for anything that needs no judgement saves the whole call and never fails unpredictably.

## Combining strategies

Savings overlap, so compute a combination directly; never add the separate savings.

```
C_total = R_shared + sum over classes i of ( f_i * C_path_i ) + sum of ( e_i * redo_i )
```

1. Split requests into classes (for example easy and hard) with shares `f_i` that sum to 1.
2. Give each class exactly one path.
3. Charge a shared triage call once, not once per strategy.
4. Add the redo cost for each path that can fail.

Rules:

- **Input and output strategies stack.** Trimming the prefix and compressing the output act on different tokens.
- **Two strategies for the same class exclude each other.** An easy request is answered by the small model or sent with a short context, not both.
- **A strategy only saves on the requests still reaching it.** Once the small model takes the easy share, trimming saves only on the rest.
- **Anything that diverts traffic lowers the hit rate of what remains.**
- **Input compression and caching conflict.** Compressing the prompt changes the prefix. Compress only the uncached tail, or use a deterministic compressor.

## Quality risk

| Strategy | Can it change the answer? | What to measure |
|---|---|---|
| 1. Stable prefix | No | Nothing |
| 2. Keep-alive ping | No | Hit rate with and without pings |
| 3. Trimmed prefix | Yes, when needed context is dropped | Wrong-route rate |
| 4. Short context | Yes, same cause | Answer quality on the short path |
| 5. Small model answers | Yes, when a hard request is judged easy | Bad-answer rate on diverted requests |
| 6. Compress, then expand | Yes, invention and loss of voice | Faithfulness of the write-up to the notes |
| 7. Thinking level | Yes, on hard requests | Quality per route at each level |
| 8. Batch pricing | No, only latency | Nothing |
| 9. Patches | Rarely; malformed patches | Patch apply failures |
| 10. Response reuse | Yes, with similarity matching | Wrong-match rate |
| 11. Coalescing | Slightly; answers can interfere | Quality versus separate calls |
| 12. History compaction | Yes, lost detail | Recall of earlier facts |
| 13. Code | No, if the rule is right | Rule coverage |

Judge every strategy on cost per correct result, not cost per request. A cheaper request that needs a retry is not cheaper.

## What to measure

Per route or role, from usage logs:

- Input tokens, cached input tokens and output tokens per request.
- Thinking tokens, separately from visible output.
- Size of the stable prefix and of the volatile part.
- Cache hit rate: cached input tokens divided by cacheable tokens.
- Time between requests that share a prefix.
- Share of requests that are easy, on your own definition, checked on a sample.
- Share of requests that can wait.
- Share of requests that repeat.
- For conversations: tokens added per turn and number of turns.

## Provider parameters

Read in December 2026. Verify against the providers' own pages before relying on them.

| Model | Input | Cached input | Output | Per 1M tokens |
|---|---|---|---|---|
| Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | |
| Gemini 4 Neon | $3.00 | $0.15 | $15.00 | |
| Gemini 4 Carbon | $4.00 | $0.20 | $20.00 | |
| Gemini 3.5 Flash-Lite | $0.30 | $0.03 | $2.50 | |
| Claude Haiku 5.5 | $0.10 | not confirmed | $0.50 | prompts up to 100k tokens |
| Claude Haiku 4.5 | $1.00 | $0.10 | $5.00 | |

| Rule | Gemini 4 | Anthropic |
|---|---|---|
| Caching mode | Implicit only; no cache objects | Explicit markers |
| Write multiplier `w` | 1 (no surcharge, no storage fee) | 1.25 for 5 minutes, 2 for 1 hour |
| Read price | 5% of input | 10% of input |
| Minimum `M` | 4,096 tokens | 512 on Haiku 5.5; 4,096 on Haiku 4.5 |
| Uncached tail `T_min` | 2,050 tokens | 0 |
| Retention | Best-effort, up to 24 hours, no guarantee | 5 minutes or 1 hour, renewed on read |
| Batch tier | 50% of standard | 50% of standard |

## Worked example

Illustrative inputs, not measurements: Gemini 4 Hydrogen with Claude Haiku 5.5; `S` = 21,000; `U` = 300; `h` = 0.5; output 3,000 tokens on a normal request and 1,000 on an easy one; `f` = 0.3; trimmed prefix 8,000 at `h_r` = 0.4; short context 2,000; small-model answer 300; router instructions 800; route label 20; `e` = 0.05.

| Path | Cost per 1,000 requests | Against baseline |
|---|---|---|
| One cached prefix (baseline) | $36.23 | |
| Trimmed prefix | $28.82 | -20% |
| Small model answers the easy share | $29.18 | -19% |
| Short context for the easy share | $32.31 | -11% |
| Small model + trimmed prefix | $24.06 | -34% |
| Short context + trimmed prefix | $27.19 | -25% |

The two single savings behind the best combination add up to about 40%; combined they give 34%.

The same combination, with a 200,000-token context trimmed to 76,000, ranges from a 57% saving to a 9% loss depending only on the two hit rates. Measure them first.

## Related tools

- Caching calculators: [prompt-cache-lab](https://github.com/Forgesaroj/prompt-cache-lab), [llm-tco-calculator](https://github.com/Piaodiver/llm-tco-calculator)
- Cache-miss diagnosis: [prefixcash](https://github.com/Isk4R1oT/prefixcash), [prompt-cache-lint](https://github.com/Gamttae/prompt-cache-lint)
- Input compression: [LLMLingua](https://github.com/microsoft/LLMLingua)
- Terse output: [jOutputMunch](https://github.com/jgravelle/jOutputMunch), [struct](https://github.com/cyne-labs/struct)
- Cost per task: [llm-cost-per-task](https://github.com/bobbyhalljr/llm-cost-per-task)
- Curated lists: [awesome-llm-cost](https://github.com/theluckystrike/awesome-llm-cost), [awesome-llm-token-optimization](https://github.com/pleasedodisturb/awesome-llm-token-optimization)

## Limits of this document

- The equations model list prices. They ignore rate limits, tiered pricing above a prompt size, and volume discounts.
- Hit rates are inputs, not predictions. Nothing here estimates them for you.
- Latency is not modelled. Several strategies add a call.
- The small model's own cache discount is ignored; it is small unless the small model is given a large context.

## Licence

Copyright 2026 yaerhf. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0): you may share and adapt this work, including commercially, if you give credit.
