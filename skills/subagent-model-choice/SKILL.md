---
name: subagent-model-choice
description: "Picks a model and effort level for a subagent, decides whether to spawn one at all, and says how to brief it and check its answer. Use before launching a subagent, when choosing between haiku, sonnet, opus and fable, when setting low/medium/high/xhigh/max effort, when helpers cost too much or come back wrong, or when writing an agent file. Trigger words: which model, effort, subagent, delegate, spawn, helper brief."
---

# Subagent model choice

The table and effort levels below are advice from use, not measured results. We have not run the same job across models and compared.

## First: should you spawn one?
A helper starts with only your brief, and you get back only its summary. Detail is lost both ways.

**Do it yourself when**
- it is a handful of tool calls, or you know which file to open
- each step depends on what you just learned
- the owner is going back and forth with you on it
- writing the brief would take longer than the job

**Spawn when**
- parts can run side by side without touching the same files
- it means reading a lot to get a short answer
- you want eyes that didn't do the work

If you can't write a clear brief, you don't understand the job well enough to hand it off. Look a bit further first.

## Pick by job
Choose the role first. The aliases are today's Claude names and will date; swap in what you have.

| Job | Role | Example alias | Effort to start with |
|---|---|---|---|
| Find files, list things, simple extraction | fast/cheap | `haiku` | low |
| Fixed-format edits with a clear pattern | fast/cheap or everyday | `haiku`, `sonnet` | low to medium |
| Read-only study of one topic | everyday | `sonnet` | medium |
| Build a well-specified batch | everyday | `sonnet` | medium to high |
| Build something tricky, or debug an unclear cause | strongest reasoning | `opus` | high |
| Merge many studies into one plan | strongest reasoning | `opus` or `fable` | high to xhigh |
| Review before something ships | reviewer | `fable` or `opus` | high |

## Pick the effort
- **low**: the answer is there to be found, and a mistake is cheap and easy to see.
- **medium**: normal work with a clear brief.
- **high**: several things have to fit together, or a mistake would be hard to spot.
- **xhigh**: a plan or design that other work will be built on.
- **max**: rare. Use it when a high or xhigh try fell short and you can say why more thinking would help.

Rules of thumb:
- Spend on the step others inherit (the plan, the review), save on the steps you can check in seconds.
- When a cheap helper fails, read its brief first. A vague brief fails on any model. If the brief was fine, move up one step in model or effort, not both, so you learn which one mattered.
- Don't retry the same brief on the same model and hope.
- If the owner has set a model or budget, use theirs.

An agent file can fix these with the `model` and `effort` fields ([Claude Code docs on subagents](https://code.claude.com/docs/en/sub-agents)). With no `model` line, a helper normally uses the session's model, which may cost more than the job needs.

## Brief it like a peer
Write for a capable colleague who just walked in. Include:

1. **Goal**, and what the result is for.
2. **What you know**, including what you ruled out. Mark guesses as guesses.
3. **Where to look**: paths, not pasted files.
4. **Scope**: files it owns, files it must not touch.
5. **Limits**: read-only or not, no pushing or publishing, any shared-machine rules.
6. **Done means**: the check to run, after the last edit.
7. **Report**: what to send back, how long, and "say what you weren't sure of."

Don't hand over your favorite answer and ask if it's right. Ask the open question, or you will tend to get your own guess back.

For builders, [builder-brief](../../templates/builder-brief.md) is a fill-in version.

## Check claims yourself
A helper's mistakes sound as sure as its findings. When we merged one wave of 12 studies, checking them against the code turned up 6 wrong or overstated claims.

- Open the file and line behind any claim you will act on or repeat.
- Run the tests yourself. "All tests passed" was often from before the builder's last edit.
- If two helpers disagree, go to the source. Don't take a vote.
- Tell the owner what you checked and what you are only passing along.

Stop checking when the leftover claims wouldn't change what you do next.

## Learned
Format: `- YYYY-MM-DD (who): what happened, what to do now`
