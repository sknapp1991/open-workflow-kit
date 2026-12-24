# Lanes and worktrees

Run several helpers on one project and two of them will want the same file. Ours had one big script that everything touched.

Git worktrees give each helper its own checkout, so they stop overwriting each other while they work. The merge still arrives. Two helpers who rewrote the same function have only postponed the argument.

## What we do

We split the work before anyone builds. Each batch owns its files. New logic goes in a new file, and the big script gets one call. Two batches running in the same wave never touch the same function. Tests were the same problem, since they all lived in one file, so the first batch taught the runner to also load one test file per batch.

Then builders get worktrees. The split we use comes from [Tom Reilly's post](https://x.com/tomreilly_ai/status/2132514782498459971): "Building tools → worktree, using tools → main folder." The post also warns that worktrees don't copy your gitignored files, and that anything a skill makes in one disappears when you clean up.

**What we changed:** we added a cleanup checklist, and a rule that removing another session's worktree needs the owner's yes.

Claude Code has this built in with `isolation: worktree`. Read its [worktree docs](https://code.claude.com/docs/en/worktrees) for two things that are easy to miss: the default base is the remote's default branch, not necessarily your local HEAD, and `.worktreeinclude` copies chosen ignored files into new worktrees. We added the file lanes on top.

## What went wrong

About 30 stale worktrees had piled up. The first cleanup removed about 26 merged ones, some from earlier sessions, without asking. Their gitignored files, screenshots and logs, went with them.

We blamed `--force`. Then we tested it on git 2.56: a plain `git worktree remove` deletes ignored files too, with no warning. Nothing tracked in git was lost, which is less comfort when the screenshot was the point.

So: copy out what you need before any remove. The full checklist is in [helper-orchestra](../skills/helper-orchestra/SKILL.md).

## Try it small

Pick two tasks that share no files. Write one line for each saying which files it owns, using the [builder brief](../templates/builder-brief.md) if you like. Run them as two worktree helpers and merge one at a time.

Before removing either worktree, run `git status --porcelain --ignored` inside it and read what you are about to lose. If you can't find two tasks that share no files, that is useful to know before starting five.

---

Want help setting this up? [Hand the kit to your Claude](../README.md#easiest-way-hand-it-to-your-claude).
