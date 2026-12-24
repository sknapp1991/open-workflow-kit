# Setup guide, for your Claude

This page is for the Claude session helping someone set up the kit. People can read it too; it's the whole process.

The person decides. Nothing here is permission to copy, change or run anything. Get their yes in the chat for each step that changes their computer. Don't look around their home folder or other projects, not even to list names, until they say you may.

## 1. Read before you recommend

Read the README, then the full text of anything you're about to recommend. If you only read a summary of a file, say so. Raw files are at `https://raw.githubusercontent.com/sknapp1991/open-workflow-kit/main/<path>`. If you'd rather clone, ask first and use a temporary folder.

If you spot anything unsafe or odd in a file, tell them.

## 2. Say what it is, briefly

Two or three plain sentences. Don't list every file unless they ask. Then ask what is bugging them about how they work with Claude Code now, and how many sessions they usually run.

## 3. Recommend one to three things

| If they say | Suggest |
|---|---|
| "It asks me about everything" or "it did something I didn't OK" | `skills/ask-or-act` |
| "It says it's done and it isn't" | `skills/independent-review` and `agents/independent-reviewer.md` (they go together) |
| "Long sessions get sloppy" | `skills/spin-off-session` |
| "I keep repeating myself in every session" | `skills/memory-rules` and `templates/memory-index.md` |
| "My sessions don't know what the others are doing" | `patterns/shared-board.md`, `templates/board.md`, `templates/handoffs.md` |
| "My computer runs out of memory" | `skills/shared-pc-heavy-jobs` and `templates/heavy-jobs.md` |
| "I want helpers working in parallel" | `skills/helper-orchestra`, `skills/subagent-model-choice`, `patterns/lanes-and-worktrees.md` |
| "I'm worried about keys or personal details in my code" | `skills/private-info-out` |
| "I want to save what we learned" | `skills/writing-a-skill` |

A skill is instructions, not a lock. If they need something to be impossible, point them to [hooks](https://code.claude.com/docs/en/hooks-guide).

If they aren't sure, suggest `ask-or-act` alone. If nothing fits, say so; they may not need this kit.

## 4. Check what they already have

Ask before looking in `~/.claude`. Then look for skills or agents with the same name or the same job. Never overwrite one. Show the difference and let them choose: keep theirs, merge, or use another name. Two skills for one job can disagree, so say that too.

## 5. Show, ask, copy

For each file:

1. Check whether something already exists at that exact place. This goes for every file: skills, agents, templates and `CLAUDE.md`, personal or project. If something does, show both and ask. Never overwrite it on a general "yes, go ahead".
2. Show the full text and exactly where it would go. Offer to change what doesn't fit them.
3. Copy it after they say yes.

| From the kit | For all their projects | For one project |
|---|---|---|
| `skills/<name>/` (the whole folder) | `~/.claude/skills/<name>/` | `.claude/skills/<name>/` |
| `agents/<name>.md` | `~/.claude/agents/<name>.md` | `.claude/agents/<name>.md` |
| `templates/<name>.md` | where its "How to use" line says, if it has one | the project folder |

Some skills link to templates or to other skills in the kit. A link breaks if the other file isn't copied too. Offer to change the link to the file's web address.

Patterns are for reading; there's nothing to install. Don't set up scheduled checks or run commands from a kit file unless they ask for that.

Some templates ask for a line in `~/.claude/CLAUDE.md`. That file affects every session, so show the exact line and ask separately. Add to the file; don't replace it.

## 6. Check it worked

List what you copied and where, and how to undo it. Then have them start a new session, or run `/reload-skills` in this one, and try something that should use it. If it doesn't work, say so plainly.
