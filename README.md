# icm-weekly-brief

A complete, copyable ICM workspace: the weekly-brief pipeline from the
[ICM Handbook](https://learnicm.com/examples). It collects sources, drafts a
brief from the collected material only, and checks every factual sentence
against the evidence.

## Quick start

1. Open `weekly-brief/` in your AI agent.
2. Read `CONTEXT.md` first — it holds the rules that apply everywhere.
3. Run the three numbered folders in order, one at a time:
   `01_collect` → `02_draft` → `03_check`. Each step ends with a one-line
   `pass:` / `fail:` verdict in its `check.md`; let the verdict decide when
   to move on.

## Structure

- `weekly-brief/` — the workspace itself: `CONTEXT.md`, `catalog.md`, three
  step folders, and `_shared/style.md`.
- `examples/failed-run/` — the two failures from the demonstration runs, kept
  as teaching examples:
  - `01-missing-published/` — a shelf file saved without the `## published`
    heading; the check caught it and the task file gained the fix line.
  - `02-unsupported-claim/` — a brief sentence that is true but supported by
    nothing in the shelf; the check report ends in `fail:`.

## Expected result

A 300–400 word brief and a `03_check/report.md` that starts with `pass:`.

## Data disclosure

The workspace instructions (`CONTEXT.md`, `task.md`, `check.md`,
`catalog.md`, `style.md`) are the real files. The run artifacts — the shelf
sources, `brief.md`, and `report.md` — come from a real execution: on
2026-12-06 an AI agent followed exactly these files, collected the two
sources named in `01_collect/input.md` (an Anthropic engineering post and
the AGENTS.md format page), drafted the brief from the shelf only, and
wrote the support table. All three step checks passed on that run.

`examples/failed-run/` is different: it holds teaching reconstructions on
synthetic data (reserved domains `devtool.example`, `opensource.example`),
kept because the two failures show what the check steps catch.

## Further reading

https://learnicm.com/examples
