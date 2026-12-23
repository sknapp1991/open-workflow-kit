# Thanks

Who we learned from, what we took, and what we added. Being listed here doesn't mean anyone endorses this kit.

## Tom Reilly (@tomreilly_ai on X)

[Post, December 14, 2026](https://x.com/tomreilly_ai/status/2132514782498459971), about finding 36 leftover worktrees (3.6 GB).

- **We took:** the rule "Building tools → worktree, using tools → main folder", and two warnings: worktrees don't copy your gitignored files, and anything a skill makes in one disappears when you clean up.
- **We added:** a checklist to run before removing a worktree (finished, merged, no real edits, ignored files copied out, lock checked), and the rule that another session's worktrees need the owner's yes. We added both after getting it wrong ourselves.
- **Where:** [helper-orchestra](skills/helper-orchestra/SKILL.md), [lanes and worktrees](patterns/lanes-and-worktrees.md)

## The Claude Code docs (Anthropic)

- [Worktrees](https://code.claude.com/docs/en/worktrees): isolated helpers, `.worktreeinclude`, base branch, locks. **We added:** file lanes, and a merge gate for when the work comes back.
- [Subagents](https://code.claude.com/docs/en/sub-agents): agent files, tools, model, effort. **We added:** a reviewer that can only read, and briefs that name who owns which file.
- [Skills](https://code.claude.com/docs/en/skills): the format, and how descriptions load. **We added:** one owner per skill, dated "Learned" lines, and a review before a new skill is trusted.
- [Memory](https://code.claude.com/docs/en/memory): CLAUDE.md, imports, and the point that it's context, not enforcement. **We added:** who may write, labels for who said what, and a changelog.

Did we miss a credit? Open an issue and we'll fix it.
