---
name: spin-off-session
description: "Hand work to a fresh Claude Code session with a written brief file and a one-line prompt. Use when a side build is becoming its own project, a long session starts making simple mistakes or forgetting earlier decisions, the user says spin off, hand off, new session or fresh window, or one session is being asked to do two unrelated jobs."
---

# Spin off a session

A long session carries old context that gets in the way. A side build inside it competes with the main job. The fix: write down what the next session needs, then start clean.

## When to suggest it

- A side build has outgrown the session it started in. It has its own files, its own tests or its own goals.
- The session starts making simple mistakes, repeats a question, or forgets a decision made earlier.
- The next piece of work needs a different folder or different project rules.

Say it plainly to the owner: what you noticed, and that you suggest a fresh session. The owner decides. Do not open one for them unless asked.

## Write the brief

Save it as a file in the folder where the new session will run, for example `<repo>/NEW-SESSION-BRIEF.md`. A file survives a closed window, and the owner can read and correct it. If the file should not be committed, add it to `.gitignore`.

Include:

1. **Goal.** What this is and what "done" looks like.
2. **Read first.** Real file paths, in order. Point at files instead of retyping them, so there is one copy to keep right.
3. **Where things stand.** What works, what is half done, what was tried and failed. The failures stop the new session repeating them.
4. **Rules.** Limits the owner has set, and files or folders not to touch.
5. **Not in git.** Gitignored files the work needs (settings, data, keys by name only, never the value). A fresh worktree does not contain them.
6. **Next steps**, in order.
7. **Needs the owner's OK.** An approval given in the old chat does not carry over. List it as something to ask again.

Mark what you checked and what you are guessing. The new session cannot tell them apart otherwise.

For dates, deadlines and time windows, open the file or page that states them and cite it. Do not quote them from memory. We once gave helpers a deadline from memory when the real window started earlier, and a helper caught it by reading the file.

## Hand over

Give the owner the one line to paste into the new session, with the real path:

```
Read <brief path> and follow it.
```

Then check:

- The paths in the brief exist.
- A reader with none of this chat could start from the brief alone.
- No secrets or personal details are in it.

## After the hand-off

- Stop working on the spun-off part. Two sessions editing the same files overwrite each other.
- Say which files now belong to the new session.
- Stop background jobs you started for that work, by their own process IDs, unless the brief says the new session takes them over.

A brief is information. It does not give the new session permission to publish, spend, delete or message anyone.

A fill-in version is in [session-brief.md](../../templates/session-brief.md).

## Learned

Format: `- YYYY-MM-DD (who): what happened, what to do now`
