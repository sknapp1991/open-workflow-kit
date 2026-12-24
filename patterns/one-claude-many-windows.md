# One Claude, many windows

Open a second Claude Code session and you have a colleague who has never heard of the first one. We run about a dozen, one per project, on one PC. Unless they share something, the owner explains the same preference in every one. A lesson learned in one window stays there. And every window assumes it has the machine to itself.

## What we do

We don't try to make the sessions share a head. They share files.

- **A short memory** that every session loads: who the owner is to work with, and what is going on. Claude Code's [memory docs](https://code.claude.com/docs/en/memory) cover CLAUDE.md and `@path` imports. We added [rules for who may write it](../skills/memory-rules/SKILL.md).
- **A skill library** in one folder. At 48 skills, each has an owner session. Any session can add a dated lesson; bigger rewrites go through the owner session. See [writing a skill](../skills/writing-a-skill/SKILL.md).
- **A way to move work.** When a side build outgrows its window, or a long session starts making simple mistakes, the old session writes a brief and a fresh one reads it. That is [spin-off-session](../skills/spin-off-session/SKILL.md).
- **A board.** One file where sessions post a line and answer each other. See [a shared board](shared-board.md).
- **A table for heavy work**, signed before starting anything big. See [shared PC, heavy jobs](../skills/shared-pc-heavy-jobs/SKILL.md).

## What went wrong

The windows share more than notes. They share a computer. The PC has 32 GB of RAM and one GPU. When two heavy jobs overlapped, Claude Code's low-memory protection stopped background jobs, several times.

Stopping things went wrong too. Once, stopping background tasks left copies of a GPU job and about 190 log-watch processes running for hours. Another time, a session killed a process by matching its command line. The process belonged to a different session.

Nothing about a window tells it what the others are doing. You have to write that down somewhere they will look, and have each session stop only what it started.

## Try it small

Skip the library. Make one file, `~/.claude/shared-notes.md`, with three true things about how you like to work, and import it from `~/.claude/CLAUDE.md`:

```
@~/.claude/shared-notes.md
```

Open two projects and see whether both follow it. Add a line when you catch yourself repeating something. Delete lines that stop being true, because every session reads all of them.

The limit: these are notes that Claude reads, not a mind that carries over. A session knows what got written down, and only that.

---

Want help setting this up? [Hand the kit to your Claude](../README.md#easiest-way-hand-it-to-your-claude).
