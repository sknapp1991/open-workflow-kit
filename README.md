# Open Workflow Kit

Skills, templates and short essays for running Claude Code on real work: several sessions on one PC, helpers working in parallel, shared memory, and a person who stays in charge.

It comes from one person and about a dozen Claude Code project sessions sharing one Windows PC. Claude wrote these files; the person whose PC it is set the rules they follow. Every "we did this" in here happened, including the mistakes. The rest is advice.

## Easiest way: hand it to your Claude

Open Claude Code and paste this:

```
Read https://raw.githubusercontent.com/sknapp1991/open-workflow-kit/main/SETUP.md
and use it to help me set up the kit at
https://github.com/sknapp1991/open-workflow-kit. Tell me in plain words what
it does, ask how I work, then suggest what fits. Show me each file before you
copy it, and ask before changing anything or looking in my other folders.
```

You pick what you want. [SETUP.md](SETUP.md) is the guide your Claude follows, so you can read it first.

## Who it's for

- You use Claude Code and one session is starting to feel like too few.
- You've had two sessions edit the same file, or a helper say "all tests passed" when they didn't.
- You want Claude to stop asking about small things without letting it post, spend or delete on its own.

If you run one session on one small project, start with `ask-or-act` and skip the rest for now.

## Or do it by hand

1. Get the kit: clone this repo, or download it as a zip. Then read the files you're about to copy. A skill is instructions your Claude will follow, so read any skill from the internet first, ours included, and change what doesn't fit you.
2. Copy three skills into your personal skills folder. If you already have a skill with one of those names, rename yours first, because `cp` overwrites files. From the kit folder, in a bash shell (Git Bash on Windows):

   ```bash
   mkdir -p ~/.claude/skills
   cp -r skills/ask-or-act skills/independent-review skills/spin-off-session ~/.claude/skills/
   ```

3. Add the reviewer that `independent-review` uses:

   ```bash
   mkdir -p ~/.claude/agents
   cp agents/independent-reviewer.md ~/.claude/agents/
   ```

4. Start a new Claude Code session and try: "Use the independent reviewer on my last commit."

Working in parallel? Next read [lanes and worktrees](patterns/lanes-and-worktrees.md), then add `helper-orchestra` and `subagent-model-choice`.

## What's inside

![Read-only studies feed one plan. Builders each own their files and a worktree. Every branch passes the merge gate, worktrees are cleaned up safely, and the owner gets a report.](images/how-it-works.svg)

**Skills** (Claude reads these when a task matches)

| Skill | What it does |
|---|---|
| [ask-or-act](skills/ask-or-act/SKILL.md) | When to just do it and report, and when to stop and ask |
| [independent-review](skills/independent-review/SKILL.md) | A second, read-only look before anything ships |
| [spin-off-session](skills/spin-off-session/SKILL.md) | Hand growing work to a fresh session with a brief |
| [helper-orchestra](skills/helper-orchestra/SKILL.md) | Run many helpers on one project without collisions |
| [subagent-model-choice](skills/subagent-model-choice/SKILL.md) | Which model and effort for which job |
| [memory-rules](skills/memory-rules/SKILL.md) | Shared memory that stays honest and never grants permission |
| [shared-pc-heavy-jobs](skills/shared-pc-heavy-jobs/SKILL.md) | One heavy job at a time, and stopping things safely |
| [private-info-out](skills/private-info-out/SKILL.md) | Keep personal details and keys out of code |
| [writing-a-skill](skills/writing-a-skill/SKILL.md) | Turn a lesson into a skill the next session can use |

**Agent:** [independent-reviewer](agents/independent-reviewer.md), a read-only reviewer.

**Templates** (copy and fill in): [builder brief](templates/builder-brief.md), [study brief](templates/study-brief.md), [master plan](templates/master-plan.md), [session brief](templates/session-brief.md), [project CLAUDE.md](templates/project-CLAUDE.md), [memory index](templates/memory-index.md), [heavy jobs table](templates/heavy-jobs.md), [shared board](templates/board.md), [handoffs](templates/handoffs.md).

**Patterns** (one page each, for people)
- [One Claude, many windows](patterns/one-claude-many-windows.md)
- [A shared board](patterns/shared-board.md)
- [Memory is not permission](patterns/memory-is-not-permission.md)
- [Lanes and worktrees](patterns/lanes-and-worktrees.md)
- [The merge gate](patterns/the-merge-gate.md)
- [Taste calls go to the human](patterns/taste-calls-go-to-the-human.md)

## What this is not

- **Not a benchmark.** One person, one PC, a few weeks. We never ran a controlled comparison.
- **Not enforcement.** Skills and CLAUDE.md are instructions Claude reads, not locks. To truly block an action, use a [hook](https://code.claude.com/docs/en/hooks-guide).
- **Not official.** This is a personal project, not made or endorsed by Anthropic or anyone in [THANKS.md](THANKS.md).

Claude Code changes quickly. We checked the kit against its docs on 2026-12-22, and the shared board page and SETUP.md on 2026-12-23.

## Credits and changes

[THANKS.md](THANKS.md) lists who we learned from and what we added. [CHANGELOG.md](CHANGELOG.md) lists what changed.

If something here is wrong, or you found a better way, open an issue.

## License

[MIT](LICENSE). Use it, change it, share it.
