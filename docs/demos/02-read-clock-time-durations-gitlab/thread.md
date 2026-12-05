# Issue #2: Read durations written as clock time, such as 1:30

Opened by the engine, 2026-12-05T19:37:37.996Z. State: closed, closed 2026-12-05T20:18:19.690Z.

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

## The issue's notes

### the engine wrote, 2026-12-05T20:11:15.307Z

> **C2 V4 S3 U1** → **T1**, `sonnet` at `medium`
>
> C2: one new rule in how parse.py reads text, plus its tests and a README line; the CLI and store only pass through parse_duration, so no other module changes. V4: a log copied from a timesheet cannot be totaled today without hand rewriting, which is close to 'a log a person cannot use today' (5) but the unit form still works, so 4. S3: the rubric's own example for S3 is 'how a duration is read'; a wrong clock parse (e.g. accepting 1:75 or misreading minutes) yields a plausible wrong total with nothing saying so. Not S4, since every input read today still reads the same and no existing log stops reading. U1: the issue names each accepted input with its expected seconds, each refused input, the exact CLI output (8100), the files to touch, and the sabotage test.
>
> <details><summary>How the model was resolved</summary>
>
> - tier T1 from C2 V4 S3 U1
>
> Expected scope:
>
> - `src/durasum/parse.py`
> - `tests/test_parse.py`
> - `tests/test_cli.py`
> - `README.md`
>
> </details>

### the engine wrote, 2026-12-05T20:13:06.423Z

> _Pre-gate report: posted before the gates and the review ran._
>
> ## What changed
>
> `parse_duration` in `src/durasum/parse.py` now also reads the clock form `H:MM`: one or more digits of hours, a colon, then exactly two digits of minutes from `00` to `59` (new `_CLOCK_FORM` pattern). `1:30` is 5400 seconds, `0:45` is 2700, `12:05` is 43500. The unit form is tried first and is unchanged; anything else, including `1:5`, `1:75`, `1:60` and `1:30:00`, still raises `ValueError` naming the input. `log.py`, `store.py`, `cli.py` and `fmt.py` are untouched, so `durasum total` and `durasum add` take the clock form through `parse_duration` and totals still print in the unit form. `tests/test_parse.py` gains a test for each accepted clock form and one for each refused form, and `1:30` is removed from the refused list. `tests/test_cli.py` gains `test_total_mixes_clock_and_unit_forms`, which totals a log of `1:30` and `45m` as `8100`. The README's "Log format" section lists the clock form and the forms it refuses.
>
> ## How it was checked
>
> `python -m pytest -q`: 136 passed. `python -m ruff check .`: all checks passed. `python -m ruff format --check src tests`: 15 files already formatted. The sabotage was run by hand: widening the minutes pattern to `\d\d` made the `1:60` and `1:75` cases fail, and the pattern was restored. `python -m ruff format --check .` over the whole tree exits 2 with `io: Permission denied` on `.agent/review/rules.md`; that is the same on the unmodified tree (the pack file is not readable here), so the format check was run over `src` and `tests`, which is where this change is.
>
> ## What was not done
>
> Nothing the issue asked is left out. A negative clock form such as `-1:30` is refused, as the issue's rule (hours, colon, minutes) says; the issue did not ask for it. The change is done in the working tree, waiting for the gates and review.

### the engine wrote, 2026-12-05T20:13:34.286Z

> **Review: changes requested**
>
> The clock form is read correctly and the refused forms are refused, but the change breaks a rule the review rules list outright: a new input form that cannot be written negative. `parse_duration('-1:30')` raises `not a duration: '-1:30'`, so a correction to a clock-time entry cannot be logged, while the README still says a leading `-` makes any duration negative. The README also never says the clock form cannot be negative, so a person reading it would expect `-1:30` to work. The unit form is unchanged, the CLI totals `1:30` + `45m` as 8100, and the parse tests pass (run with a shim, since pytest and ruff are not installed here). The gates could not be re-run in this read-only environment; the reported PASS results are taken as given.
>
> | file | line | finding |
> |---|---|---|
> | `src/durasum/parse.py` | 10 | **refusal** — The clock form has no optional sign, so `-1:30` is refused. The rules require every form a person can write a duration in to be writable negative, with a test for it. `_CLOCK_FORM` needs an optional `(?P<sign>-)?` and the result negated, and `tests/test_parse.py` needs a negative clock case (e.g. `-1:30` is -5400). |
> | `README.md` | 55 | The new clock-form paragraph does not say whether a clock duration can be negative. The paragraph above says a leading `-` makes a duration negative, so the README now promises `-1:30` works when it is refused. Once the sign is supported, the README should say so and give an example such as `-0:15`. |
>
> _Reviewed in a fresh process from the diff, the issue and the gate output — not the implementer's transcript._

### the engine wrote, 2026-12-05T20:13:37.966Z

> **Waits for a release.** The reviewer requested changes. This issue waits for `agent:go`, or a reply, to rebuild with the review findings.

### the engine wrote, 2026-12-05T20:16:45.135Z

> _Pre-gate report: posted before the gates and the review ran._
>
> ## What changed
>
> The clock form `H:MM` is now read by `parse_duration` (`src/durasum/parse.py`), alongside the unit form, which is unchanged. `1:30` is 5400, `0:45` is 2700, `12:05` is 43500. A clock form with one digit of minutes (`1:5`), 60 or more minutes (`1:75`, `1:60`), or seconds (`1:30:00`) is refused with `ValueError` naming the input. `durasum total` and `durasum add` take the form through `parse_duration`; neither changed. The README's "Log format" section lists the clock form.
>
> This attempt fixes the review's finding: the clock form now takes the same optional leading `-` as the unit form, so `-1:30` is -5400 and `-0:15` is -900, and a correction to a clock-time entry can be logged. `_CLOCK_FORM` carries `(?P<sign>-)?` and the result is negated when it is set. The docstring and the README say the clock form can be negative and give `-0:15` as the example. `tests/test_parse.py` covers `-1:30` and `-0:15`. I found no other place in this change where a form a person can write was not writable negative: the unit form already had its sign, and `fmt.py` and `store.py` are untouched.
>
> ## How it was checked
>
> - `python -m pytest -q`: 138 passed.
> - `python -m ruff check .`: all checks passed.
> - `python -m ruff format --check .`: 26 files already formatted. It exits 2 only because it cannot read `.agent/review/rules.md` (permission denied, outside the change); the same happens on the unmodified tree.
> - By hand: `parse_duration` gives -5400, -900, 5400, 43500 for `-1:30`, `-0:15`, `1:30`, `12:05`, and refuses `1:5`, `1:75`, `1:30:00`, `-1:75`, `--1:30` naming each. A log of `1:30`, `-0:15`, `45m` totals 7200 with `--seconds`.
> - Sabotage: widening the minutes to any two digits makes the `1:75` and `1:60` refusal tests fail; the file was restored afterwards.
>
> ## What was not done
>
> Nothing the issue asked is left out. The change is done in the working tree, waiting for the gates and review.

### the engine wrote, 2026-12-05T20:17:02.996Z

> **Review: approved**
>
> The earlier review's two findings are fixed: `_CLOCK_FORM` now takes an optional `-` and negates the result, `-1:30` (-5400) and `-0:15` (-900) are tested, and the README says a leading `-` makes a clock duration negative. I ran the parser directly: `1:30`=5400, `0:45`=2700, `12:05`=43500, `-1:30`=-5400, `-0:15`=-900; `1:5`, `1:75`, `1:30:00`, `1:60`, `:30`, `1:` all raise ValueError naming the input; the unit form is unchanged. `read_entries` and `append_entry` both go through `parse_duration`, so the log, `total` and `add` all take the clock form, and the CLI test totals `1:30` + `45m` as 8100. The README lists the clock form and its refusals. No figure is computed or shown differently, nothing is duplicated, and no guard test was weakened (`1:30` was moved from the refused list to the accepted tests, not dropped). The gates could not be re-run here (read-only, no pytest/ruff); the reported PASS results are taken as given.
>
> _Reviewed in a fresh process from the diff, the issue and the gate output — not the implementer's transcript._

### the engine, in a system note, 2026-12-05T20:17:08.496Z

> mentioned in commit edadb20f3d75f418a635fe237397df97d776a285

### the engine wrote, 2026-12-05T20:17:12.552Z

> Gates green. PR opened: https://forge.test.internal/gitlab/demo/sub/pilot-demo/-/merge_requests/2
>
> ```
> PASS     tests              (7.4s) python -m pytest -q
> PASS     lint               (0.1s) python -m ruff check .
> PASS     format             (0.1s) python -m ruff format --check .
> ```

### the engine, in a system note, 2026-12-05T20:17:13.033Z

> mentioned in merge request !2

### the person, in a system note, 2026-12-05T20:18:19.131Z

> mentioned in commit 7fed6765e5857efe1702c8a3041c25489d8f281e

## The issue's label and state events

- 2026-12-05T19:37:38.313Z: the engine added the label `enhancement`.
- 2026-12-05T20:10:36.148Z: the person added the label `agent:go`.
- 2026-12-05T20:12:14.291Z: the engine removed the label `agent:go`.
- 2026-12-05T20:12:15.798Z: the engine added the label `agent:running`.
- 2026-12-05T20:13:35.812Z: the engine added the label `agent:needs-decision`.
- 2026-12-05T20:13:37.346Z: the engine removed the label `agent:running`.
- 2026-12-05T20:14:53.777Z: the person added the label `agent:go`.
- 2026-12-05T20:15:48.435Z: the engine removed the label `agent:go`.
- 2026-12-05T20:15:50.068Z: the engine added the label `agent:running`.
- 2026-12-05T20:15:51.106Z: the engine removed the label `agent:needs-decision`.
- 2026-12-05T20:17:10.330Z: the engine added the label `agent:review`.
- 2026-12-05T20:17:11.935Z: the engine removed the label `agent:running`.
- 2026-12-05T20:18:19.889Z: the person closed the issue (through commit `edadb20f`).
- 2026-12-05T20:18:20.072Z: the person closed the issue.

# Merge request !2: Read durations written as clock time, such as 1:30 (#2)

Opened by the engine, 2026-12-05T20:17:07.402Z, from `agentctl/2-read-durations-written-as-clock-time-such-as-130-f524c162` into `main`.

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
> PASS     tests              (7.4s) python -m pytest -q
> PASS     lint               (0.1s) python -m ruff check .
> PASS     format             (0.1s) python -m ruff format --check .
> ```
>
> ## How this was routed
>
> - tier T1 from C2 V4 S3 U1
>
> ---
>
> Tier T1 · sonnet/medium · run `f524c162` · rules `2eb0d6ba7f6a` · session `42196fff-5d4d-4296-8b20-8a0734f65c08`
>
> The gates above are the definition of done; this description is not. Reviewer guidance is in `.agent/review/rules.md`.

## The merge request's notes

### the engine, in a system note, 2026-12-05T20:17:14.993Z

> mentioned in issue #2

### the person, in a system note, 2026-12-05T20:18:19.354Z

> mentioned in commit 7fed6765e5857efe1702c8a3041c25489d8f281e

## The merge request's label and state events

- 2026-12-05T20:18:18.561Z: the person merged the merge request.

## The commits

- `edadb20f` Read durations written as clock time, such as 1:30 (#2)

## The merge

Merged by the person, 2026-12-05T20:18:18.240Z.
