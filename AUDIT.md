# Audit guide for coding agents

Give this file and `README.md` to a coding agent working in the repository of an LLM-backed service. It tells the agent how to measure the service and report which cost strategies would pay.

## Instructions to the agent

You are auditing what this service pays for LLM API calls. Work read-only: do not change the service, and do not make billed API calls unless the user approves them.

### 1. Find the calls

- Locate every place the service calls an LLM API. Group the calls into routes: one route per distinct purpose or role.
- For each route, record the model, the thinking or effort setting, and how the prompt is assembled, in order.

### 2. Measure each route

Use the service's usage logs or the provider's usage export. If neither exists, say so and estimate from the code, marking every estimate as an estimate.

Per route, report:

- Requests per day, and the typical gap between requests that share a prefix.
- Input tokens, cached input tokens, output tokens, and thinking tokens if reported separately.
- `S`: the tokens that are identical across requests. `U`: the tokens that change.
- `h`: cached input tokens divided by cacheable tokens.
- The share of spend that is input and the share that is output.

### 3. Check the prefix

For each route, list anything that changes before the end of the stable content: timestamps, IDs, unsorted serialized data, a varying tool list, a varying thinking setting. Each one is a cache breaker.

### 4. Evaluate every strategy

For each of the 13 strategies in `README.md`, and for each route:

- State whether it applies, in one line.
- If it applies, compute the cost with the strategy and the break-even condition, using the route's measured numbers and the provider's current prices. Look the prices up; do not trust the table in `README.md` to be current.
- Name the variable you could not measure, if any, and what value would make the strategy pay.

### 5. Combine

Compute the best combination per route with the rules in "Combining strategies". Do not add separate savings.

### 6. Report

Lead with the total current cost and the cost under the recommended combination. Then give one table per route:

| Strategy | Applies | Cost now | Cost with it | Depends on | Quality risk |
|---|---|---|---|---|---|

End with:

- The measurements that are missing, and the cheapest way to get each.
- The strategies that can change answers, and how the user should measure the error rate before enabling them.

Do not recommend a strategy whose saving depends on a number you did not measure without saying so in the same sentence.
