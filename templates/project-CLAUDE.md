<!-- How to use: save as CLAUDE.md in your project root, fill the <placeholders>, delete what does not apply, and keep it short. -->

# <Project name>

<One or two lines: what this is and who uses it.> Example: "Project A is a command-line tool that turns CSV files into reports."

## Commands
- Run: `<command>`
- Test: `<command>` (passing means <zero failures, exit code 0>)
- Build: `<command>` (heavy: <yes/no, peak memory>)

## Layout
- `<folder>/`: <what lives there>
- `<folder>/`: <what lives there>
- Not in git: `<files>`, needed for <reason>

## How we work here
- Run the tests after your last edit, then report. Say what you verified and what you are guessing.
- New logic goes in a new file when `<big shared file>` is involved.
- Before starting a heavy job, sign `<shared heavy-jobs table>`.
- Look up deadlines and time windows in `<file>`; don't quote them from memory.

## Ask the owner first, every time
- Anything public: push, deploy, publish, post
- Money and accounts
- Deleting anything you didn't make yourself in this session, including another session's worktrees
- Messages to people
- <project-specific>

Routine follow-through on a plan the owner already approved: do it, then report.

## Never
- Put keys or personal details in code, config, comments or commits.
- <project-specific>

## Gotchas
- <something that looked right and was not, and what to do instead>

This file guides Claude; it does not enforce anything. To truly block an action, use a PreToolUse hook.
