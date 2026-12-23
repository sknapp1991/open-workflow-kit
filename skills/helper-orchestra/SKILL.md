---
name: helper-orchestra
description: "How one Claude Code session runs several subagent helpers on one project: read-only studies, one ranked plan with file ownership, builders in worktrees, a merge gate, safe worktree cleanup, and a report. Use when splitting a build across helpers, running parallel studies, writing a master plan, assigning lanes or files, merging helper branches, checking whether tests really passed, or removing old worktrees. Trigger words: orchestrate, parallel helpers, subagents, lanes, batches, git worktree remove, stale worktrees, merge gate."
---

# Helper orchestra

One session conducts. It owns the plan, the merges and the talk with the owner. Helpers each play one part and report back.

Use this when the work splits into parts that don't wait on each other. If it is a few tool calls, or each step needs the last one's answer, do it yourself. Two or three helpers is a good first try.

Where this comes from: one person, one Windows PC, a few weeks of use. On one day, 12 read-only study helpers ran in parallel on one project, and one synthesis helper merged their work into a plan of 16 batches. We have no controlled comparison against working alone.

## 1. Study wave (read-only)
- One topic and one output file per helper. Give them all the same shared brief: the goal, what is already decided, what to read, what "done" looks like. Template: [study-brief](../../templates/study-brief.md).
- Studies change no project files. They need no worktree.
- Ask for file and line references, and for guesses to be marked as guesses. The next step has to be able to check them.
- Skip this wave if you already know the code well enough to write the plan.

## 2. One plan
One helper, or you, merges the studies into a single ranked plan. Use your strongest reasoning model here, because every builder inherits its mistakes ([subagent-model-choice](../subagent-model-choice/SKILL.md)).

- Check each study claim the plan depends on against the code, and list the ones that were wrong. Our synthesis helper found 6 wrong or overstated claims. One study said briefly slowing the engine's time scale would not change the simulation. It would: the engine shrinks the physics step too.
- Split the work into batches. For each: goal, files it owns, files it must not touch, what it waits for, how to test it. Template: [master-plan](../../templates/master-plan.md).
- Put choices about look, feel or scope in a list for the owner. Don't let a builder settle them.
- Show the owner the plan before builders start, unless they already approved this work.

## 3. Lanes: who owns which file
- Two batches in the same wave never edit the same function. Better, never the same file.
- If everyone needs one big file, put new logic in a new file and give the big file a single call to it.
- Look for shared files nobody thinks about: the test file, changelog, config, lockfile. All 73 of our tests lived in one file. The first batch made the runner also load one test file per batch, so nobody had to edit the shared one.
- If a builder needs a file outside its lane, it stops and reports. You decide.

## 4. Builders
- Give each builder that edits code its own worktree (`isolation: worktree`). Helpers that only read or run tools can use the main folder.
- **Check the base.** New worktrees start from the remote's default branch, so they can miss commits you haven't pushed. Set `worktree.baseRef` to `"head"` in settings to start from your local HEAD.
- **Worktrees don't get your gitignored files.** List the ones builders need in `.worktreeinclude`. Anything gitignored that is made in a worktree goes when the worktree goes, so have builders name any output worth keeping.
- Brief each builder with its batch from the plan, its lane, the test command and the report you want. Template: [builder-brief](../../templates/builder-brief.md).
- Tell builders to commit to their own branch, and never to merge, push or deploy.
- Point helpers at the file that holds a deadline or shared limit. One of our sessions quoted a quiet window from memory and had it wrong. A helper caught it by reading the file.
- Run heavy jobs (GPU, big builds) one at a time across all helpers.

## 5. Merge gate
Merge one branch at a time. Bring the current main branch into the helper's branch first, so you test what you are about to ship. Then run the tests yourself. All of these must hold:

1. Zero failures.
2. No script, parse or import errors anywhere in the output.
3. The runner's final DONE line is there.
4. Exit code 0. Read it from the test command itself, not from a pipe after it.
5. No test ended without a result. No result counts as a failure.
6. A second full run also passes, to catch order-dependent tests and timing flakes.
7. The diff only touches files in the builder's lane.

Why so strict: our first gate only counted FAIL lines. A test file that failed to parse printed no FAIL line, it just vanished, and the gate let it through. If your runner has no DONE line or test count, add one before relying on it.

Don't accept "all tests passed" from a report. In our runs it was often from before the builder's last edit. For risky changes, also get a review from someone who didn't write the code ([independent-review](../independent-review/SKILL.md)).

If the gate fails, send the output back to the same builder. Don't merge and promise a fix.

## 6. Safe worktree cleanup
This is for worktrees your own helpers made in this session. You can remove those, and their merged branches, without asking, and report it after.

Print a KEEP/REMOVE list first, with a reason for each. Remove a worktree only if **all** of these hold:

1. The helper's finish notice arrived.
2. Its branch is merged: `git merge-base --is-ancestor <branch> <main-branch>` exits 0. (Squash-merged branches fail this. Keep them and ask.)
3. No real edits: `git -C "<wt>" diff --ignore-cr-at-eol --quiet && git -C "<wt>" diff --cached --ignore-cr-at-eol --quiet` exits 0.
4. No untracked files: `git -C "<wt>" ls-files --others --exclude-standard` prints nothing.
5. No ignored files you need: `git -C "<wt>" status --porcelain --ignored` lists them with `!!`. A `!!` folder is one line, so look inside. Copy out what you need before **any** remove, forced or not.
6. If `git worktree list --porcelain` shows it locked, the process ID in the lock reason belongs to your session or is dead. Check the program name too, because IDs get reused. If the reason has no ID and you can't tell whose it is, keep it.

Then, from the main folder:

```
git worktree unlock "<wt>"      # only if locked and step 6 passed
git worktree remove "<wt>"      # --force only if the only dirt is line endings
git branch -d <branch>          # not -D
git worktree prune
```

Never use `-f -f` to push past a lock. If git refuses, find out why.

**Another session's worktree:** show the owner the list and get their yes first.

Our slip: about 30 stale worktrees had piled up. The first cleanup removed about 26 merged ones, some from earlier sessions, without asking. Nothing in git was lost, but the gitignored screenshots and logs were. We blamed `--force`, then tested it on git 2.56: a plain `git worktree remove` deletes ignored files too, with no warning.

## 7. Report
Tell the owner, most important first: what works now and how you checked it, what failed or was left out, choices waiting for them, and which worktrees you kept or removed. "The helper said so" is not a check.

## Learned
Format: `- YYYY-MM-DD (who): what happened, what to do now`
