# Master plan: <project>

How to use: the synthesis step fills this from the study files; the conducting session then runs it top to bottom and keeps the status column current.

## Goal
<What is true when the plan is done.>

Studies read: `<folder>` (<count> files). Base branch: `<branch>` at `<commit>`.

## Lane rules
- A lane is a set of files that one builder owns at a time.
- Two batches in the same wave never edit the same file or the same function.
- New logic goes in a new file. A shared big file gets one call into it.
- Tests: <one test file per batch>, so nobody edits a shared test file.
- Builders commit on their own branch. Only the conducting session merges.
- Merge gate: <zero failures, no script or parse errors, final line present, exit code 0, run twice>. A test that reports no result counts as a failure.

| Lane | Owns |
|------|------|
| <A> | `<paths>` |
| <B> | `<paths>` |

## Batches
Model is a role: fast/cheap, everyday or strongest reasoning.

| # | Batch | Model | Size | Owns | Waits for | Tests | Status |
|---|-------|-------|------|------|-----------|-------|--------|
| 1 | <test runner loads one file per batch> | everyday | S | `<paths>` | none | `<command>` | todo |
| 2 | <Project A: CSV export> | everyday | M | `<paths>` | 1 | `<command>` | todo |

Size: **S** small, **M** a few files, **L** large; consider splitting it.

## Waves
Batches in a wave run at the same time. The next wave starts after this one is merged and passes the gate.

| Wave | Batches | Lanes | Heavy jobs | Done |
|------|---------|-------|------------|------|
| 1 | 1 | <A> | <none> | |
| 2 | 2, 3 | <A, B> | <which> | |

## Corrections to the studies
Claims checked against the code that were wrong or overstated.

1. `<study file>` said <claim>. The code shows <fact> (`<file:line>`). Effect on the plan: <change>.
2. <...>

## Needs the owner's OK
| Item | Why it needs a yes | Recommendation | Answer |
|------|--------------------|----------------|--------|
| <item> | <public / money / accounts / delete / message / taste> | <what and why> | |

## Parked
| Item | Why not now | What would bring it back |
|------|-------------|--------------------------|
| <item> | <reason> | <trigger> |
