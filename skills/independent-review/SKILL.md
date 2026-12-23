---
name: independent-review
description: "Gets work checked by a read-only reviewer that did not do it, then handles the findings: HIGH/MED/LOW, fix, re-test after the last edit, second pass for HIGH. Use before anything public ships, before a merge or deploy that matters, before trusting a study, plan or new skill, after a big build, or when a result looks too good. Trigger words: review this, second opinion, check my work, ready to ship, reviewer, findings."
---

# Independent review

Whoever did the work reads what they meant, not what is there. A reviewer that starts fresh doesn't have that problem.

In one early batch of studies on a project of ours, every review found at least one real flaw. Reviewing the plan for this kit turned up 3 high-severity problems, plus a wrong explanation we had been repeating.

## When
- Before anything goes public: a post, a deploy, a release.
- Before merging a change that would be hard to undo.
- Before acting on a study, a plan, or a result that looks too good.
- When you add or rewrite a skill: check it against the files it was written from.

Skip it for small things you can check yourself in a minute.

## Set up the reviewer
Copy [independent-reviewer.md](../../agents/independent-reviewer.md) into `~/.claude/agents/` (all projects) or `.claude/agents/` (one repo). Claude Code should pick up a new agent file within seconds. Once, ours didn't, so if Claude can't find it, start a fresh session.

No agent file? Start any subagent that did not do the work and tell it: read only, change nothing, report findings as HIGH, MED or LOW with a file and line for each. Prefer one whose tools are limited to Read, Grep and Glob. An instruction can be missed; a missing tool can't be used.

Don't fork your own session for this. A fork carries your reasoning with it.

## What to hand it
- **The files or diff**, by path. A reviewer without a shell can't run `git diff`, so save the diff to a file and give it the path.
- **The goal**, and who will read or use the result.
- **The rules it must meet**: spec, style rules, privacy rules.
- **The sources** behind any facts, so it can check them.
- **What to look at hardest**, as a question: "Can this lose data?"
- **Raw test output**, if tests matter. It can't run them.

Leave out your defense of the work and your verdict. "I think this is fine, please confirm" gets you a confirmation.

Never hand over passwords, keys or tokens.

## Severity
- **HIGH**: wrong, unsafe, leaks private information, loses data, or breaks the main purpose. Don't ship until it is fixed.
- **MED**: a real problem that someone will hit. Fix now, or tell the owner why not.
- **LOW**: small or a matter of taste. Fix if cheap.

## Handle the findings
1. **Check each one** against the file. Reviewers make mistakes too. If you reject a finding, write down why.
2. **Fix the cause, then search for the same problem elsewhere.** It is often in more than one place.
3. **Re-test after the last edit.** Any edit, even a comment, makes earlier test results old. Our builders often reported "all tests passed" from before their final change.
4. **If there was a HIGH, get a second pass** on the fixed version. Give it the finding and the changed files, and ask what the fix may have broken.
5. **Stop** when no HIGH is left and each MED is fixed or explained. If a second pass still finds HIGH problems, don't keep looping: rethink the approach or take it to the owner.

Choices about look, tone or scope go to the owner, whatever the reviewer prefers.

## It reviews, it does not approve
"No findings" means one reader found nothing. It is not permission to publish, spend or delete. That still comes from the owner. See [ask-or-act](../ask-or-act/SKILL.md).

## Report
Tell the owner what was reviewed, how many HIGH/MED/LOW, what you fixed, what you rejected and why, what is still open, and whether tests ran after the last edit.

## Learned
Format: `- YYYY-MM-DD (who): what happened, what to do now`
