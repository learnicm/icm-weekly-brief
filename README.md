# icm-weekly-brief

The worked example from the [ICM Handbook](https://learnicm.com/examples): a complete
ICM pipeline workspace that produces a weekly brief — collect sources, draft from
the collected material only, then check every factual sentence against it.

```
weekly-brief/
├── CONTEXT.md
├── catalog.md
├── 01_collect/
│   ├── task.md
│   ├── check.md
│   ├── input.md
│   └── shelf/
│       ├── source-01.md
│       └── source-02.md
├── 02_draft/
│   ├── task.md
│   ├── check.md
│   └── brief.md
├── 03_check/
│   ├── task.md
│   ├── check.md
│   └── report.md
└── _shared/
    └── style.md
```

## How to use it

Point your agent at `CONTEXT.md` first. It holds the rules that apply everywhere.
Each numbered folder holds `task.md` (what to read, write, and refuse) and
`check.md` (one line each, `pass:` / `fail:`). Run the folders in order, one at a
time, and let the check verdict decide when to move on.

## A note on the content

`01_collect/shelf/`, `02_draft/brief.md` and `03_check/report.md` hold the output of
the demonstration run described on the site. The source material is sample data.
`report.md` ends in `fail:` on purpose — it shows the one kind of failure the check
step exists to catch: a sentence that is true but supported by nothing in the shelf.
