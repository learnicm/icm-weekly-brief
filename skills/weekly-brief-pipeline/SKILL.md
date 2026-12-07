---
name: weekly-brief-pipeline
description: Run a three-step weekly brief pipeline where each step is a numbered folder ending in a one-line pass/fail check - collect from a fixed source list, draft from the collected evidence only, then check every factual sentence against it. Use when the work repeats on a schedule (weekly brief, digest, report, release summary) and the output has to be checkable by a reader, or when someone asks for an ICM-style workspace with checks. This is one worked pipeline from ICM Handbook (learnicm.com/examples), not the upstream icm-architect skill.
---

# Weekly brief pipeline (ICM workspace)

A weekly brief: collect sources into a shelf, draft from that shelf only, then check every factual sentence against it. The brief is not the point. The point is that each step ends in a verdict a reader can check without trusting anyone's opinion.

## When this fits

- The work repeats on a schedule: a weekly brief, a digest, a release summary.
- The output has to be checkable. A reader should be able to ask "where did that number come from?" and get a file name.
- The agent should work one folder at a time instead of loading everything at once.

Not a fit for one-off questions, or for work where no source list exists.

## The shape

```
01_collect/   read input.md -> one shelf file per source -> check.md says pass: or fail:
02_draft/     read only 01_collect/shelf/ -> write brief.md -> check.md says pass: or fail:
03_check/     read brief.md and the shelf -> write report.md -> check.md says pass: or fail:
```

Two more files sit at the root: `CONTEXT.md` holds the rules every step reads, `catalog.md` names everything and stores nothing.

## How to run it

1. **Copy the workspace into the target folder.** The files ship with this plugin under `weekly-brief/` (relative to this skill: `../../weekly-brief/`); on GitHub: https://github.com/learnicm/icm-weekly-brief/tree/main/weekly-brief . Copy the folder, keep the file names, replace the contents.

2. **Read `CONTEXT.md` before anything else.** It holds the rules that apply everywhere: word count, which sources count as evidence, banned phrases, the definition of done. A rule that only applies to one step belongs in that step's `task.md`, never in `CONTEXT.md`.

3. **Edit `01_collect/input.md`** to name this run's sources, one per line.

4. **Run one step at a time.** Read that step's `task.md`, do the step, then read that step's `check.md` and report the verdict. Do not open the next step's folder until the verdict reads `pass:`. A check that returns a sentence gets argued with; a check that returns one word does not.

5. **Stop at `fail:` and fix the cause, not the output.** If the collect check fails because a heading is missing, the task file is missing a rule. Do not edit the artifact to make the check pass.

6. **Never merge the check step into the draft step.** `03_check/task.md` says that an unsupported sentence gets reported, not fixed. A checking step that also repairs the draft is a second draft with a clipboard.

## Before you trust the workspace

Open a step folder with no memory of the conversation and answer three questions from the files alone: Where am I? What is the input? What does done look like? If any answer needs a sentence starting with "well, you have to know that...", the workspace is not finished.

## What is in this package

- `weekly-brief/` - the workspace itself, with real `task.md` and `check.md` files.
- `weekly-brief/01_collect/shelf/`, `weekly-brief/02_draft/brief.md`, `weekly-brief/03_check/report.md` - the artifacts of one real run on 2026-12-06: two sources collected, a 320-word brief drafted from the shelf only, and a support table where every factual sentence names its shelf file.
- `examples/failed-run/` - two failure cases kept as teaching examples: a shelf file saved without its `## published` heading, and a brief sentence that is true but supported by nothing. Both are teaching reconstructions on synthetic data, not the original artifacts.

## Where this comes from

ICM Handbook is an independent third-party guide to Interpretable Context Methodology (https://learnicm.com/), not affiliated with the project authors. The method's paper is arXiv 2603.16021, "Interpretable Context Methodology: Folder Structure as Agentic Architecture" by Jake Van Clief and David McDermott. The upstream skill that designs ICM workspaces is https://github.com/RinDig/icm-architect - this plugin is one worked pipeline, not a replacement for it.
