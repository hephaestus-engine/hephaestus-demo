# The demos

Each demo is one issue from `demo/issues/`, filed on a fresh copy of this
repository (the README's "Resetting a demo") and worked by the engine as it is
on the day, untuned. A demo shows the engine scoring the issue, routing it,
building the change, running the gates, reviewing it and opening a pull
request a person merges, with what each step cost.

| Demo | Issue file | What it is | Recording |
|---|---|---|---|
| 1. A plain fix | `demo/issues/01-hours-print-their-minutes-twice.md` | A one-line defect in how a total is printed, with a failing test. | [`01-hours-print-their-minutes-twice/`](01-hours-print-their-minutes-twice/README.md): 2026-12-03, on Kubernetes, every job on Copilot; [`01-hours-print-their-minutes-twice-gitlab/`](01-hours-print-their-minutes-twice-gitlab/README.md): 2026-12-05, on Kubernetes against self-managed GitLab CE, every job on Copilot |
| 2. A small feature | `demo/issues/02-read-clock-time-durations.md` | A request to read durations written as clock time, such as `1:30`. | [`02-read-clock-time-durations/`](02-read-clock-time-durations/README.md): 2026-12-03, on Kubernetes, every job on Copilot; [`02-read-clock-time-durations-gitlab/`](02-read-clock-time-durations-gitlab/README.md): 2026-12-05, on Kubernetes against self-managed GitLab CE, every job on Copilot |

A third issue, `demo/issues/later/03-total-a-log-per-tag.md` (a feature
across two modules and the command), is kept for a possible later demo. It
is not in the current set, no recording of it is planned, and
`scripts/seed.py` files it only when named.

## What each demo does

A demo's recording shows what its run did: the score and tier the engine
gave the issue, the build, the gates, each review's findings and each retry
when there are any, and how the run ended.

Each issue names in backticks only the files its change touches, because
the engine reads an issue's expected scope from those names and floors the
model by it: an issue that named `src/durasum/store.py` that way would send
even a plain fix to the strongest model. `tests/test_issue_files.py` holds
the issues to that.

**Demo 1, a plain fix.** The issue asks for one line in
`src/durasum/fmt.py` to change and for the `xfail` marker to come off the
test that states the right output. Its recording is in
[`docs/demos/01-hours-print-their-minutes-twice/`](01-hours-print-their-minutes-twice/README.md),
and its recording on GitLab in
[`docs/demos/01-hours-print-their-minutes-twice-gitlab/`](01-hours-print-their-minutes-twice-gitlab/README.md),
each in the layout below.

**Demo 2, a small feature.** The issue asks `parse_duration`
(`src/durasum/parse.py`) to read durations written as clock time, such as
`1:30`, too. Its recording is in
[`docs/demos/02-read-clock-time-durations/`](02-read-clock-time-durations/README.md),
and its recording on GitLab in
[`docs/demos/02-read-clock-time-durations-gitlab/`](02-read-clock-time-durations-gitlab/README.md),
each in the layout below.

## How a demo is recorded

A recording is a directory named after its issue file,
`docs/demos/NN-slug[-FORGE][-RUN]/`: `-gitlab` when the work source is not
GitHub, and `-2`, `-3` and so on for a later run of the same demo, kept
beside the first. For example `01-hours-print-their-minutes-twice/`,
`01-hours-print-their-minutes-twice-gitlab/` and
`01-hours-print-their-minutes-twice-2/`. Each holds:

| File | What it holds | How it is made |
|---|---|---|
| `README.md` | The header: the date of the run; the engine's commit; the deployment shape (one desktop with Docker, or Kubernetes); the work source (GitHub, or GitLab); and the runtime and model of each job - triage, build, review, and each retry or mend. Then a short account of what happened, including anything that did not go as expected. | Written by hand from the trace and the thread. |
| `thread.md` | The issue thread and the pull or merge request, saved: every comment the engine and people posted, the review findings, the merge. | Saved from the forge after the merge. |
| `trace.jsonl` | The engine's record of the issue: each attempt's tier, routing, gates, verdicts, and each operation's usage and cost. | `agentctl trace export <issue> --repo <checkout> --out trace.jsonl` (JSON Lines). |
| `scorecard.md` | The engine's trial scorecard over the trace, once the engine has one. | The engine's scorecard command over `trace.jsonl`. |
| `dashboard-issue.png` | A screenshot of the engine dashboard's view of the issue. | Taken after the merge. |

### Cost, and what it is not

Costs are shown in tokens and in USD **as the export states them**: the
engine prices each operation at the provider's API list price, an
**API-equivalent** figure. It is not what anyone paid. A run on a
subscription is not billed per token, and no recording shows a person's or
an organisation's real spend: no invoice, no subscription bill, no account
usage page.

Every figure keeps the engine's provenance markers beside it, as the export
records them:

- `source` - where the row came from (`cli_result`, `transcript`,
  `reconstructed`);
- `fidelity` - how much of the truth it is (`exact`, `partial`, `estimated`,
  `lower_bound`);
- `model_source` - whether the model was the one that `served` the call or
  the one routing `requested`;
- on each attempt, `usage_gap_severity`, and on each row,
  `cost_unknown_reason`.

**An unknown cost is shown as unknown**, never as zero, and a total that
holds a `lower_bound` row says so.

### Honest outcomes

A demo is recorded as it ran. A run that does not behave as expected is
recorded, not re-run until it looks right; a second run is a second
recording beside the first, and both are kept. A bug a demo exposes in the
engine is reported to the engine as its own issue, with the recording.

### Nothing private

A recording is scanned for personal data before it is committed. The people
in a thread are named by their role (the maintainer, the reviewer), the
trace export's own redaction stays as it is, and no address, token or
private repository name appears in any file.

## Replaying a demo

1. Reset the demo repository: the README's "Resetting a demo" pushes the
   starting point, tagged `demo-start`, to a fresh, empty repository, names
   that repository in the manifest, and files the issues with
   `scripts/seed.py`.
2. Point the engine at a clone of the new repository and check the pack with
   `agentctl check <clone>`.
3. Release the demo's issue for a run by adding the `agent:go` label to it,
   and record the run as above.
