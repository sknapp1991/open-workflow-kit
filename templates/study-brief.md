# Study brief

How to use: fill the `<placeholders>`, copy it once per topic, and give each copy to one study helper.

## Topic
<One topic only.> Example: "How Project A loads and saves user settings."

## Why
<The decision this study will feed.>

## Read first
- `<path>`
- `<path>`

## Rules
- Read-only. Don't edit code, run builds, install anything or change settings.
- Write exactly one file: `<output path>/<topic>.md`. Nothing else.
- Other studies cover: <topics>. Leave those to them.
- If you run a measurement, it must change nothing and be light on memory.

## Evidence
- Give `file:line` for every statement about the code.
- Tag every finding:
  - **(seen)** you read it in the code or files
  - **(measured)** you ran it; give the command and result
  - **(sourced)** a document or page says so; give the link
  - **(guess)** inference; say what would confirm it
- A synthesis step will check claims against the code. Don't round a guess up.

## Output file
1. **Summary**, five lines at most
2. **Top 10**, ranked, most valuable first (fewer is fine; don't pad)

| Rank | Finding and proposed change | Where (`file:line`) | Tag | Effort |
|------|-----------------------------|---------------------|-----|--------|
| 1 | <finding -> change> | `<file:line>` | (seen) | S/M/L |

Effort: **S** one small edit, **M** a few files, **L** a batch of its own.

3. **Needs the owner's OK:** items that are public, cost money, touch accounts, delete things, message people or change how the product looks or feels
4. **Not checked:** what you skipped and why

## Report back
The output path and three lines. The detail stays in the file.
