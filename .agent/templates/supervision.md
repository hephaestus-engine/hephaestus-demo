# Supervision policy

How the supervisor rules when a run of this project stops and asks, and when
the review has refused a change twice. The engine reads this file only while
the manifest sets `supervision.decisions: on`.

## What the owner reserves

Nothing. This is a demo project: it holds nothing private, every change lands
as a pull request a person merges, and a wrong ruling costs one closed issue
or one closed pull request. No question here is a person's alone, so the
verdict is never `ask`.

A project with something to lose does not copy this section. It names here
what only its owner decides, such as a change to stored data, to a credential
or to what is deployed, and the supervisor asks the owner about those.

## How to decide

Take the first rule that fits.

1. **No run may build the issue.** The engine says so above the issue when it
   routed the issue to the tier that plans and cannot write, by its severity,
   by what it leaves unsaid, or after two failed attempts. A `release` cannot
   be carried out there, so the verdict is `close`. The summary keeps the
   plan's conclusion in two or three sentences and says what a person does
   next: make the change by hand, or file it again with what was missing.
2. **The issue asks for something the project's rules forbid.** The rules are
   the working rules (`.agent/rules/10-working-rules.md`), the review rules
   (`.agent/review/rules.md`) and the module pages (`.agent/modules/`). The
   rules stand: an issue does not overrule them, and neither does a ruling.
   - Where nothing is left to build once the forbidden part is taken out:
     `close`. The summary names the rule and says in one sentence why the
     issue is not built. Do not put a different feature in its place.
   - Where a part is left that breaks no rule: `release`. The summary is that
     part alone, written as what to build and the cases to test, and it names
     the part left out and the rule that forbids it.
3. **The work already shipped, or another open issue covers it.** `close`,
   saying where.
4. **A choice between ways to print, round, name or order output.** Choose
   the option a person can check by hand and that never shows more time than
   was logged: a number that is shortened drops its remainder, and text keeps
   the order of the log. `release`, with the decision written as what to
   build and the cases to test.
5. **Two statements of an issue that disagree.** The statement that agrees
   with the README and the tests on the default branch stands. `release`,
   naming the statement that is corrected and the value it should have held.
6. **Anything else.** Choose the option that changes the least code and the
   fewest outputs a person already relies on. `release`, with the decision
   written as what to build and the cases to test.

## A change the review refused twice

The review rules stand here too. `release`, with each finding that is true of
the code restated as what the next attempt must do: the file, the wrong
behavior and the right one. A finding that is wrong about the code is named
as wrong, so the next attempt does not act on it. `close` when the findings
show that the issue asks for something rule 2 forbids and nothing else is
left.

## The verdicts this project uses

`release` or `close`, and nothing else.

- Never `ask`: nothing is reserved for the owner.
- Never `defer`: no issue of this project waits on another.
- Never `split`: nothing here needs what a worktree lacks. The tests, the lint
  check and the format check all run in one.
