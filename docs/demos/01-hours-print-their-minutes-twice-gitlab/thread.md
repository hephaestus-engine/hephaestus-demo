# Issue #1: A total of an hour or more prints the hour again in its minutes, as 1h 90m

Opened by the engine, 2026-12-05T19:37:36.744Z. State: closed, closed 2026-12-05T20:05:37.797Z.

> ## Problem / why
>
> `durasum total` prints a log's total. Every total of an hour or more comes out
> wrong: an hour and a half prints as `1h 90m`, and an exact hour as `1h 60m`.
> The minutes are counted over the whole duration instead of over what is left
> after the hours, so the hours appear twice in what a person reads. Totals
> under an hour print correctly, which is why nothing caught it.
>
> ## Current state
>
> - `format_duration` (`src/durasum/fmt.py:4`) splits a number of seconds into
>   hours, minutes and seconds. Line 13 takes the hours and leaves the rest in
>   `rest`; line 14 then takes the minutes and seconds from `remaining`, the
>   whole duration, instead of from `rest`.
> - `test_hours_and_minutes` (`tests/test_fmt.py:40`) states the right output
>   for four durations and fails today. It is marked `xfail` (line 30) so the
>   suite stays green until this issue is done; `xfail_strict` in the
>   project's pyproject.toml fails the suite if the test passes with the
>   marker still on.
>
> ## The change
>
> The change is in `src/durasum/fmt.py` and `tests/test_fmt.py`:
>
> 1. Take the minutes and seconds from what is left after the hours.
> 2. Remove the `xfail` marker from `test_hours_and_minutes`, and the comment
>    above it that explains the marker.
>
> ## Done when
>
> - [ ] `format_duration(3600)` is `1h`, `format_duration(5400)` is `1h 30m`,
>       `format_duration(3661)` is `1h 1m 1s` and `format_duration(-5400)` is
>       `-1h 30m`.
> - [ ] `test_hours_and_minutes` runs without its `xfail` marker and passes.
> - [ ] No other test changes.
> - [ ] The gates pass: tests, lint and format.
>
> ## Tests expected
>
> `test_hours_and_minutes` as it stands is the test: it fails before the change
> and passes after it. Sabotage: put line 14 back as it was and the test fails.
>
> ## What not to touch
>
> - How a duration is read, how a log is read or written, and the command
>   (parse.py, log.py, store.py and cli.py): the defect is in formatting only.
> - The other tests.
>
> ## Dependencies
>
> Blocked by: none
>
> <!-- demo-seed: 01-hours-print-their-minutes-twice.md -->

## The issue's notes

### the engine wrote, 2026-12-05T20:02:47.698Z

> **C1 V3 S2 U1** → **T0**, `haiku` at `medium`
>
> C1: a one-line edit inside format_duration (divmod from `rest` instead of `remaining`) plus removing an xfail marker and its comment in the same test file — one function and its test. V3: a wrong total a person would notice (1h 90m), but totals under an hour are fine, so not a log nobody can use. S2: the rubric's own example for S2 is 'how a total is printed' — this is display text a person can check by eye; the underlying seconds are untouched, so it is not S3 (a value computed wrongly without anything saying so). U1: the issue names the exact inputs and expected outputs (3600→1h, 5400→1h 30m, 3661→1h 1m 1s, -5400→-1h 30m), the exact lines, and the sabotage check. No inherited severity floor is stated, so none is applied. Scope is src/durasum/fmt.py and tests/test_fmt.py; no floored path (store.py) is touched.
>
> <details><summary>How the model was resolved</summary>
>
> - tier T0 from C1 V3 S2 U1
>
> Expected scope:
>
> - `src/durasum/fmt.py`
> - `tests/test_fmt.py`
>
> </details>

### the engine wrote, 2026-12-05T20:04:24.103Z

> _Pre-gate report: posted before the gates and the review ran._
>
> ## What changed
>
> `format_duration` in `src/durasum/fmt.py` now takes the minutes and seconds from `rest`, what is left after the hours, instead of from `remaining`, the whole duration. A total of an hour or more no longer prints its hours again in its minutes: `3600` is `1h`, `5400` is `1h 30m`, `3661` is `1h 1m 1s` and `-5400` is `-1h 30m`. In `tests/test_fmt.py` the `xfail` marker on `test_hours_and_minutes` and the comment above it are removed; no other test is touched. Done in the working tree, waiting for the gates and review.
>
> ## How it was checked
>
> - `python -m pytest -q`: 126 passed. Before the change, `test_hours_and_minutes` was 4 xfailed; with the fix and the marker removed it passes.
> - Sabotage: with the old line restored and the marker still on, the test xfails, so it fails without the change.
> - `python -m ruff check .`: all checks passed.
> - `python -m ruff format --check .`: 26 files already formatted. It also reports `io: Permission denied` on `.agent/review/rules.md`, a file outside the repository's source that the tool cannot read; `python -m ruff format --check src tests` passes on all 15 files.
> - By hand: `format_duration` returns `['1h', '1h 30m', '1h 1m 1s', '-1h 30m']` for the four durations in the issue.
> - `pytest` and `ruff` were not installed in the environment; they were installed at the versions pinned in `pyproject.toml` (`pytest==9.0.3`, `ruff==0.16.8`).
>
> ## What was not done
>
> - `README.md` line 116 still says the defect is planted and the test is marked `xfail`. The issue names only `fmt.py` and `test_fmt.py` and says not to touch anything else, so it is left as it is; it is a follow-up for whoever resets or retires the demo.
> - Nothing was committed, pushed or posted; the tracker work is the engine's.

### the engine wrote, 2026-12-05T20:04:42.554Z

> **Review: approved**
>
> The fix is exactly the one the issue asks for: `minutes, secs = divmod(rest, 60)` takes the minutes and seconds from what is left after the hours, and the `xfail` marker and its explanatory comment are removed from `test_hours_and_minutes`. Spot checks confirm `1h`, `1h 30m`, `1h 1m 1s`, `-1h 30m`, `2h`, `1h 1s`, and the under-an-hour and negative cases are unchanged. The diff touches only the two files the issue names, and no other test changed. `format_duration` is the only formatter, and `cli.py` is its only consumer, so no other screen or figure can disagree with it. The README already documents `1h 30m` as the output, so no user-facing behaviour changed without the README saying so. No calculation is duplicated, nothing is persisted by name, and no mutation is involved. I could not run pytest here because it is not installed in this read-only runner, so I relied on the gate output and on direct calls to the function.
>
> _Reviewed in a fresh process from the diff, the issue and the gate output — not the implementer's transcript._

### the engine, in a system note, 2026-12-05T20:04:46.181Z

> mentioned in commit 607440d8870e7b3225c5c6fc925c29a6a6698ef9

### the engine wrote, 2026-12-05T20:04:49.958Z

> Gates green. PR opened: https://forge.test.internal/gitlab/demo/sub/pilot-demo/-/merge_requests/1
>
> ```
> PASS     tests              (7.2s) python -m pytest -q
> PASS     lint               (0.1s) python -m ruff check .
> PASS     format             (0.1s) python -m ruff format --check .
> ```

### the engine, in a system note, 2026-12-05T20:04:50.536Z

> mentioned in merge request !1

### the person, in a system note, 2026-12-05T20:05:39.368Z

> mentioned in commit e8638540188d4add246491797a5ba7ca6a82e8ed

### the engine, in a system note, 2026-12-05T20:32:17.710Z

> mentioned in issue #7

## The issue's label and state events

- 2026-12-05T19:37:37.260Z: the engine added the label `bug`.
- 2026-12-05T20:02:24.824Z: the person added the label `agent:go`.
- 2026-12-05T20:03:47.803Z: the engine removed the label `agent:go`.
- 2026-12-05T20:03:49.364Z: the engine added the label `agent:running`.
- 2026-12-05T20:04:48.096Z: the engine added the label `agent:review`.
- 2026-12-05T20:04:49.322Z: the engine removed the label `agent:running`.
- 2026-12-05T20:05:38.648Z: the person closed the issue.

# Merge request !1: A total of an hour or more prints the hour again in its minutes, as 1h 90m (#1)

Opened by the engine, 2026-12-05T20:04:45.829Z, from `agentctl/1-a-total-of-an-hour-or-more-prints-the-hour-again-1762d129` into `main`.

> Closes #1
>
> ## Review focus
>
> Capability floors this change triggered — these are the paths the project has already been burned on:
>
> - none
>
> ## Gates
>
> ```
> PASS     tests              (7.2s) python -m pytest -q
> PASS     lint               (0.1s) python -m ruff check .
> PASS     format             (0.1s) python -m ruff format --check .
> ```
>
> ## How this was routed
>
> - tier T0 from C1 V3 S2 U1
>
> ---
>
> Tier T0 · haiku/medium · run `1762d129` · rules `2eb0d6ba7f6a` · session `293f197d-355b-4296-9406-8bb8b22199da`
>
> The gates above are the definition of done; this description is not. Reviewer guidance is in `.agent/review/rules.md`.

## The merge request's notes

### the engine, in a system note, 2026-12-05T20:04:51.429Z

> mentioned in issue #1

### the person, in a system note, 2026-12-05T20:05:39.682Z

> mentioned in commit e8638540188d4add246491797a5ba7ca6a82e8ed

## The merge request's label and state events

- 2026-12-05T20:05:37.158Z: the person merged the merge request.

## The commits

- `607440d8` A total of an hour or more prints the hour again in its minutes, as 1h 90m (#1)

## The merge

Merged by the person, 2026-12-05T20:05:37.082Z.
