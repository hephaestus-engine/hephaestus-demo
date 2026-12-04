# Issue #1: A total of an hour or more prints the hour again in its minutes, as 1h 90m

Opened by the person's account, 2026-12-03T21:11:28Z. State: closed, closed 2026-12-03T22:23:01Z.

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

## The issue's comments

### the engine's account wrote, 2026-12-03T22:12:45Z

> **C1 V3 S2 U1** → **T0**, `haiku` at `medium`
>
> One-line fix inside `format_duration` (use `rest` instead of `remaining` in the divmod) plus removing an xfail marker and its comment — an obvious edit inside one function with its test, so C1. The output is a total a person reads and can check by eye, so V3 and S2 (the rubric's own example for S2 is 'how a total is printed'; the wrong number is visible, not silently computed). U1: the issue names the exact inputs and expected outputs, the file and line, and the test.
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

### the engine's account wrote, 2026-12-03T22:14:10Z

> _Pre-gate report: posted before the gates and the review ran._
>
> ## What changed
>
> `format_duration` in `src/durasum/fmt.py` now takes the minutes and seconds from `rest`, what is left after the hours, instead of from `remaining`, the whole duration. An hour and a half is `1h 30m` and an exact hour is `1h`, where both used to print the hour again in the minutes. The `xfail` marker on `test_hours_and_minutes` in `tests/test_fmt.py` and the comment above it are removed; no other test changed. The README already describes the correct output (`1h 30m`), so it needed no change.
>
> ## How it was checked
>
> Done in the working tree, waiting for the gates and review. The gates were run in a throwaway virtualenv with the pinned dev dependencies (`pytest==9.0.3`, `ruff==0.16.8`), since neither is installed in the system Python:
>
> - `python -m pytest -q`: 126 passed, including `test_hours_and_minutes` without its marker.
> - `python -m ruff check .`: all checks passed.
> - `python -m ruff format --check .`: 26 files already formatted.
>
> By hand, `format_duration` returns `1h`, `1h 30m`, `1h 1m 1s` and `-1h 30m` for 3600, 5400, 3661 and -5400 seconds.
>
> ## What was not done
>
> Nothing the issue asked for is left out. `parse.py`, `log.py`, `store.py`, `cli.py` and the other tests are untouched. The full-repository `ruff check .` and `ruff format --check .` also report a permission error on `.agent/review/rules.md`, a file outside this change; `ruff check src tests` and `ruff format --check src tests` pass cleanly.

### the engine's account wrote, 2026-12-03T22:14:24Z

> **Review: approved**
>
> The fix is exactly what the issue asks: `minutes, secs = divmod(rest, 60)` takes the minutes and seconds from what is left after the hours, and the `xfail` marker and its explanatory comment are removed from `test_hours_and_minutes` with no other test changes. Spot-checked outputs match the issue's Done-when list (3600→`1h`, 5400→`1h 30m`, 3661→`1h 1m 1s`, -5400→`-1h 30m`) and the under-an-hour and negative cases are unchanged (0s, 59s, 1m, 1m 30s, 45m, 59m 59s, -15m, -1m 30s). `format_duration` is the single formatter used by `cli.py` and re-exported from `__init__.py`, so no other screen or figure can disagree; no calculation is duplicated, nothing is persisted, and no mutation or audit path is touched. README already documents `1h 30m` as the total's format, so no user-facing documentation change is needed. Note: pytest is not installed in this read-only review environment, so I could not re-run the suite; the reported gate results and the direct function checks are consistent.
>
> _Reviewed in a fresh process from the diff, the issue and the gate output — not the implementer's transcript._

### the engine's account wrote, 2026-12-03T22:14:36Z

> Gates green. PR opened: https://github.com/hephaestus-engine/hx-acceptance-c2/pull/5
>
> ```
> PASS     tests              (2.7s) python -m pytest -q
> PASS     lint               (0.0s) python -m ruff check .
> PASS     format             (0.0s) python -m ruff format --check .
> ```

# Pull request #5: A total of an hour or more prints the hour again in its minutes, as 1h 90m (#1)

Opened by the engine's account, 2026-12-03T22:14:28Z, from `agentctl/1-a-total-of-an-hour-or-more-prints-the-hour-again-92a09e7c` into `main`.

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
> PASS     tests              (2.7s) python -m pytest -q
> PASS     lint               (0.0s) python -m ruff check .
> PASS     format             (0.0s) python -m ruff format --check .
> ```
>
> ## How this was routed
>
> - tier T0 from C1 V3 S2 U1
>
> ---
>
> Tier T0 · haiku/medium · run `92a09e7c` · rules `e9f17d0ad439` · session `2a3cd9b8-1f8a-4df9-a41b-0f638e03e46a`
>
> The gates above are the definition of done; this description is not. Reviewer guidance is in `.agent/review/rules.md`.

## The pull request's comments

None.

## The reviews

None.

## The review findings

None.

## The merge

Merged by the person's account, 2026-12-03T22:22:59Z.
