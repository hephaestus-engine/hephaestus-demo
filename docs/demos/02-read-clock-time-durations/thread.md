# Issue #2: Read durations written as clock time, such as 1:30

Opened by the person's account, 2026-12-03T21:11:30Z. State: closed, closed 2026-12-03T22:23:05Z.

> ## Problem / why
>
> Timesheets write a duration as hours and minutes on a clock: `1:30` for an
> hour and a half. `durasum` refuses that form today (`not a duration: '1:30'`),
> so a log copied from a timesheet has to be rewritten by hand, line by line,
> before it can be totaled.
>
> ## Current state
>
> - `parse_duration` (`src/durasum/parse.py:10`) reads one form, the unit form
>   (`2h`, `45m`, `1h30m`, `90s`, `1h5m30s`), through the pattern at line 7, and
>   raises `ValueError` naming the input for anything else.
> - `read_entries` (`src/durasum/log.py:29`) reads the first word of each log
>   line with `parse_duration` (line 43), and `append_entry`
>   (`src/durasum/store.py:38`) checks a new entry's duration with it, so the
>   log, `durasum total` and `durasum add` all take whatever it reads.
> - `tests/test_parse.py:36` lists `1:30` among the inputs
>   `test_anything_else_is_refused_and_named` (line 38) refuses today.
> - The README's "Log format" section lists the forms a duration may take.
>
> ## The change
>
> The change is in `src/durasum/parse.py`, `tests/test_parse.py`,
> `tests/test_cli.py` and `README.md`:
>
> 1. `parse_duration` also reads the clock form `H:MM`: one or more digits of
>    hours, a colon, then exactly two digits of minutes from `00` to `59`.
>    `1:30` is 5400 seconds, `0:45` is 2700 and `12:05` is 43500.
> 2. A clock form whose minutes are not two digits or are 60 or more (`1:5`,
>    `1:75`), and one with seconds (`1:30:00`), are refused with `ValueError`
>    naming the input, as any other unreadable duration is.
> 3. `durasum total` and `durasum add` take the clock form through
>    `parse_duration`; neither changes otherwise.
> 4. The README's "Log format" section lists the clock form.
>
> ## Done when
>
> - [ ] `parse_duration` returns the values above, and refuses the inputs above
>       with `ValueError` naming them.
> - [ ] `durasum total --seconds` on a log whose entries are `1:30` and `45m`
>       prints `8100`.
> - [ ] `tests/test_parse.py` covers each accepted and each refused form above;
>       `1:30` is no longer among the refused inputs.
> - [ ] A test in `tests/test_cli.py` totals a log that mixes both forms.
> - [ ] The README lists the clock form.
> - [ ] The gates pass: tests, lint and format.
>
> ## Tests expected
>
> Each case above as its own test case, failing before the change. Sabotage:
> make the clock form accept `1:75`, and a test fails.
>
> ## What not to touch
>
> - The unit form: every input it reads today reads the same afterwards.
> - How a total is printed (fmt.py): totals are still printed in the unit form.
> - How a log is written (store.py).
>
> ## Dependencies
>
> Blocked by: none
>
> <!-- demo-seed: 02-read-clock-time-durations.md -->

## The issue's comments

### the engine's account wrote, 2026-12-03T22:15:44Z

> **C2 V5 S3 U1** → **T1**, `sonnet` at `medium`
>
> C2: a new rule in how one module reads text (parse.py) plus its tests and a README line; the CLI paths only inherit it. V5: a log copied from a timesheet cannot be totaled today at all. S3: the rubric's own anchor for 'how a duration is read' — a wrong parse yields a plausible wrong total with nothing saying so; the issue explicitly forbids changing the unit form, so S4 (existing logs stop reading) is not the risk. U1: the issue names every accepted and refused input with exact expected seconds, the CLI output, and the files to touch.
>
> <details><summary>How the model was resolved</summary>
>
> - tier T1 from C2 V5 S3 U1
>
> Expected scope:
>
> - `src/durasum/parse.py`
> - `tests/test_parse.py`
> - `tests/test_cli.py`
> - `README.md`
>
> </details>

### the engine's account wrote, 2026-12-03T22:18:18Z

> _Pre-gate report: posted before the gates and the review ran._
>
> ## What changed
>
> `parse_duration` (`src/durasum/parse.py`) now also reads the clock form `H:MM`: one or more digits of hours, a colon, then exactly two digits of minutes from `00` to `59`. `1:30` is 5400 seconds, `0:45` is 2700 and `12:05` is 43500. A clock form with one digit of minutes (`1:5`), minutes of 60 or more (`1:75`), or seconds (`1:30:00`) is refused with `ValueError` naming the input, as any other unreadable duration is. The unit form is read by the same code as before, and `log.py`, `store.py`, `cli.py` and `fmt.py` are untouched: `durasum total` and `durasum add` take the clock form through `parse_duration`, and totals are still printed in the unit form. The README's "Log format" section lists the clock form and the forms it refuses.
>
> ## How it was checked
>
> - `python -m pytest -q`: 135 passed, 4 xfailed (the planted demo-1 defect in `fmt.py`, out of scope).
> - `python -m ruff check .`: all checks passed.
> - `python -m ruff format --check .`: 26 files already formatted. The command exits 2 because `.agent/review/rules.md` is unreadable to this run by design; every file it could read is formatted.
> - The new tests fail on the old `parse.py` (7 failed) and pass on the new one.
> - Sabotage: widening the minutes pattern to `\d\d` makes `test_a_clock_form_that_is_not_hours_and_minutes_is_refused_and_named[1:75]` and `[1:60]` fail.
> - By hand: a log of `1:30` and `45m` totals `8100` with `--seconds`; `durasum add` writes `0:45` and the total becomes `10800`; `durasum add ... 1:75` exits 2 with `durasum: not a duration: '1:75'`.
>
> ## What was not done
>
> Nothing the issue asked is left out. The clock form is not accepted with a leading `-` (the issue does not ask for it), and `fmt.py` still prints totals in the unit form, as the issue requires. Done in the working tree, waiting for the gates and review.

### the engine's account wrote, 2026-12-03T22:18:36Z

> **Review: changes requested**
>
> The clock form itself is read correctly (1:30=5400, 0:45=2700, 12:05=43500, 0:00=0, 100:59=363540, surrounding spaces trimmed) and the refused forms (1:5, 1:75, 1:30:00, 1:60, :30, 1:, 1:3a) raise ValueError naming the input; the unit form is untouched, fmt.py and store.py are untouched, the CLI test totals a mixed log to 8100, and the README documents the form. One refusal applies: the new form cannot be written negative. `.agent/review/rules.md` refuses any change to input parsing that does not handle negative values the way the forms already read do, with a test for them, because a log records a correction as a negative entry. `-1:30` is refused today, and no test covers it. The issue's own text does not mention the sign, but the rule is not a judgement call, so the change cannot land as written. Note: I could not run the gates here (pytest and ruff are not installed in this read-only environment); I verified the behaviour by calling parse_duration directly with PYTHONPATH=src.
>
> | file | line | finding |
> |---|---|---|
> | `src/durasum/parse.py` | 10 | **refusal** — The clock form has no optional leading sign, so a correction written as clock time (`-1:30`) is refused with ValueError. The review rules refuse a parsing change that does not handle negative values the way the forms already read do, with a test for them; the unit form reads `-15m` and `-1h30m`, so the clock form must read `-1:30` as -5400. Add the sign to _CLOCK_FORM (and apply it as the unit form does), document it in the docstring and README, and add a test for it. |
>
> _Reviewed in a fresh process from the diff, the issue and the gate output — not the implementer's transcript._

### the engine's account wrote, 2026-12-03T22:18:42Z

> **Waits for a release.** The reviewer requested changes. This issue waits for `agent:go`, or a reply, to rebuild with the review findings.

### the engine's account wrote, 2026-12-03T22:20:17Z

> _Pre-gate report: posted before the gates and the review ran._
>
> ## What changed
>
> The review's one finding is fixed: the clock form now takes the same optional leading `-` as the unit form. `_CLOCK_FORM` in `src/durasum/parse.py` gained a `sign` group, and `parse_duration` negates the result when it is set, exactly as the unit form does. `-1:30` is -5400 and `-0:45` is -2700; `-1:75` and `--1:30` are still refused with `ValueError` naming the input. The docstring and the README's "Log format" section now say a leading `-` makes a clock form negative. `tests/test_parse.py` adds `-1:30` and `-0:45` to `test_the_clock_form_is_read`.
>
> Everything the review accepted is kept unchanged: `1:30`=5400, `0:45`=2700, `12:05`=43500, `0:00`=0, `100:59`=363540, surrounding spaces trimmed; `1:5`, `1:75`, `1:30:00`, `1:60`, `:30`, `1:`, `1:3a` refused and named; `1:30` removed from the refused list; the CLI test totalling `1:30` and `45m` to 8100; the unit form, `fmt.py` and `store.py` untouched.
>
> ## How it was checked
>
> - `python -m pytest -q`: 137 passed, 4 xfailed (the two pre-existing `fmt.py` xfails, unchanged).
> - `python -m ruff check .`: all checks passed.
> - `python -m ruff format --check .`: 26 files already formatted. The only error is `io: Permission denied` on `.agent/review/rules.md`, which this build turn is not allowed to read; `ruff format --check src tests` reports 15 files already formatted.
> - By hand with `PYTHONPATH=src`: `-1:30` -> -5400, `1:30` -> 5400, `0:45` -> 2700, `12:05` -> 43500; `1:5`, `1:75`, `1:30:00`, `-1:75`, `--1:30` each raise `ValueError` naming the input.
>
> ## What was not done
>
> Nothing the issue asks is left out. The issue's text does not mention the sign; the sign was added because the review's rules require a parsing change to read negative values the way the forms already read do. No live service is involved, so nothing needed a live check.

### the engine's account wrote, 2026-12-03T22:20:30Z

> **Review: approved**
>
> The earlier refusal is fixed: `_CLOCK_FORM` now takes an optional leading `-`, `-1:30` returns -5400 and `-0:45` returns -2700, and both are covered in `test_the_clock_form_is_read`. I checked the behaviour directly: 1:30=5400, 0:45=2700, 12:05=43500, 0:00=0, 100:59=363540, surrounding spaces trimmed; 1:5, 1:75, 1:30:00, 1:60, :30, 1:, 1:3a, -1:75 and -1:5 all raise ValueError naming the input. `durasum total --seconds` on a log of `1:30` and `45m` prints 8100, and `durasum add -1:30` writes the entry as given and subtracts it. The unit form, fmt.py and store.py are untouched, the README documents the clock form including the sign, and every "Done when" item is met. Note: I could not run the gates here (pytest and ruff are not installed in this read-only environment); I verified the behaviour by calling parse_duration and the CLI directly with PYTHONPATH=src.
>
> _Reviewed in a fresh process from the diff, the issue and the gate output — not the implementer's transcript._

### the engine's account wrote, 2026-12-03T22:20:40Z

> Gates green. PR opened: https://github.com/hephaestus-engine/hx-acceptance-c2/pull/6
>
> ```
> PASS     tests              (2.8s) python -m pytest -q
> PASS     lint               (0.0s) python -m ruff check .
> PASS     format             (0.0s) python -m ruff format --check .
> ```

# Pull request #6: Read durations written as clock time, such as 1:30 (#2)

Opened by the engine's account, 2026-12-03T22:20:34Z, from `agentctl/2-read-durations-written-as-clock-time-such-as-130-557bf2f8` into `main`.

> Closes #2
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
> PASS     tests              (2.8s) python -m pytest -q
> PASS     lint               (0.0s) python -m ruff check .
> PASS     format             (0.0s) python -m ruff format --check .
> ```
>
> ## How this was routed
>
> - tier T1 from C2 V5 S3 U1
>
> ---
>
> Tier T1 · sonnet/medium · run `557bf2f8` · rules `e9f17d0ad439` · session `1c860d7f-553b-4f16-9d3a-4d334d10e57c`
>
> The gates above are the definition of done; this description is not. Reviewer guidance is in `.agent/review/rules.md`.

## The pull request's comments

None.

## The reviews

None.

## The review findings

None.

## The merge

Merged by the person's account, 2026-12-03T22:23:03Z.
