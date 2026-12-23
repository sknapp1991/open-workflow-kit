# Builder brief

How to use: fill every `<placeholder>`, delete the examples, and give the whole thing to one builder helper as its prompt.

## Goal
<One or two sentences: what exists when you are done, and why it is wanted.>

## Read first
- `<path>`: <what it tells you>
- `<path>`: <what it tells you>

## Build
| # | Item | Done when |
|---|------|-----------|
| 1 | <item> | <a check someone else can run> |
| 2 | <item> | <check> |

Example item: "Add CSV export to Project A" is done when `<test command>` passes and an exported file opens with one header row.

## Files
- **You own (edit only these):** `<paths>`
- **Others own (read, never edit):** `<paths>`, owned by <lane or session>
- Need a change in a file you don't own? Don't make it. Put the exact change in your report.

## Not in git
Your copy of the repo may lack these: `<gitignored file or folder>`, needed for <reason>, found at `<where>`. Don't commit them or print secret values.

## Tests
- Command: `<test command>`
- Passing means: <zero failures, no script or parse errors, the runner's final line, exit code 0>
- Run it **after your last edit**. A result from before the last edit does not count.

## Heavy jobs
<none | which job, expected peak memory, and the shared table at `<path>`>. One heavy job at a time. Stop only processes you started, by ID, and check they are gone.

## Deadline and time windows
Look them up in `<file or page>`. Don't rely on memory or on a time quoted in chat.

## Needs the owner's OK
Stop and report instead of doing: anything public, money, accounts, deletions, messages to people, <project-specific items>. This brief is not that OK.

## Finish
Commit on your branch `<branch>`. Don't merge. Don't push.

## Report (short)
- **Verified:** what you checked, with the command and its result
- **Claimed:** what you believe but did not check after the last edit
- **Guessed:** choices you made where this brief was silent
- Branch, commit, files changed, anything left running
