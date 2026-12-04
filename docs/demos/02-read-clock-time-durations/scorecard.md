# Trial scorecard

From `stdin`: 1 roots, 1 work items, 2 attempts; trace format 4; window: the whole record of each root.

## Pull requests

| Measure | Value |
|---|---|
| Opened by the engine | 1, for 1 changes |
| Merged by a person | 1 |
| Share merged | 1.0 |

## Per change

| Measure | Every change with a pull request | Merged changes |
|---|---|---|
| Changes | 1 | 1 |
| Review rounds, mean (max) | 1.0 (1) | 1.0 (1) |
| Gate failures, mean (max) | 0.0 (0) | 0.0 (0) |

## Refusals

| Refusal | Attempts |
|---|---|
| Wrote where it was not allowed (`breach`) | 0 |
| Its issue closed while it ran (`issue_closed`) | 0 |

## Interventions by a person

0 in all, 0.0 per work item. By category: none.

## Time from an issue's first attempt to its pull request

Median 4 min, maximum 4 min, over 1 changes (0 without a recorded time).

## Tokens and cost, by provider and model

| Provider | Model | Rows | Input tokens | Output tokens | Rows with an unknown count | Cost (USD) |
|---|---|---|---|---|---|---|
| deepinfra | deepseek-ai/DeepSeek-V4.1-Flash-1017 | 35 | 63030 | 20666 | 0 | unknown (35 rows: model_unpriced 35) |

### Per change with a pull request

| Provider | Model | Input tokens | Output tokens | Cost (USD) |
|---|---|---|---|---|
| deepinfra | deepseek-ai/DeepSeek-V4.1-Flash-1017 | 63030.0 | 20666.0 | unknown (35 rows: model_unpriced 35) |

### Per merged change

| Provider | Model | Input tokens | Output tokens | Cost (USD) |
|---|---|---|---|---|
| deepinfra | deepseek-ai/DeepSeek-V4.1-Flash-1017 | 63030.0 | 20666.0 | unknown (35 rows: model_unpriced 35) |

## Definitions

- **Pull request opened**: An attempt recorded `landed` with no `landed_commit`, `done_by_children`, `close_outcome` or `breach`. Under `dispatch.land: pr` the engine records `landed` when it opens the change's pull request. The export does not record the land mode: under `main` the same record is a push to the default branch, or a pull request for a change that could not land twice.
- **Merged by a person**: Not in the export: the engine records no merge, and an issue's close is not one. Entered by a person with --merged; unknown otherwise. The share merged is the merged issues over the pull requests opened.
- **Change**: An issue with at least one pull request opened.
- **Review round**: An attempt recorded `changes_requested` (review refused it), up to the change's last pull request.
- **Gate failure**: An attempt with a failed gate (`gates_failed` not empty), counted the same way.
- **Refusal**: An attempt with a recorded `breach` (it wrote where it was not allowed to, a capability above its model or a protected path, and was discarded), or with `issue_closed` (its issue closed while it ran, and nothing landed).
- **Cost**: The sum of the known `cost_usd` values, at the provider's list price: what the usage would cost through the provider's API, which is not what a subscription login bills. A floor whenever a row's cost is unknown; the unknown rows are counted by `cost_unknown_reason`.
- **Provider**: Each usage row's `provider` stands in for the runtime, which a usage row does not name: a provider's subscription login and its API key are one group.
