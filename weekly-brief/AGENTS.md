# Weekly brief workspace

Entry file for this workspace. Read `CONTEXT.md` next — it holds the rules
that apply everywhere. If your agent looks for a different entry file name,
read this one first.

## What this workspace is

A weekly brief pipeline: collect sources into a shelf, draft from the shelf
only, then check every factual sentence against it.

## Where to go

| Folder | Job | Ends with |
| --- | --- | --- |
| `01_collect/` | read `input.md`, write one shelf file per source | `01_collect/check.md` |
| `02_draft/` | read only `01_collect/shelf/`, write `brief.md` | `02_draft/check.md` |
| `03_check/` | read `brief.md` and the shelf, write `report.md` | `03_check/check.md` |

Run them in that order, one folder at a time. Each step ends in a one-line
`pass:` / `fail:` verdict; do not open the next step's folder until the
verdict reads `pass:`.

## Files

- `CONTEXT.md` — the rules every step reads
- `catalog.md` — names and locations, stores nothing
- `_shared/style.md` — voice rules for the output
- `01_collect/input.md` — this run's source list
- `01_collect/shelf/` — collected evidence, one file per source
- `02_draft/brief.md` — the brief
- `03_check/report.md` — the support table
