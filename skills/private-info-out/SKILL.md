---
name: private-info-out
description: "Keep personal details and secrets out of code, config, comments and git history, and check before anything is shared. Use before a commit, push, deploy, publish or making a repo public; when writing config, a contact form or email settings; or when you spot an email address, phone number, home path, API key, token or password in a file."
---

# Keep private info out

What we keep out: real names, email addresses, phone numbers, street addresses, home folder paths, keys, tokens and passwords. This covers code, config, comments, test data, docs, logs, commit messages and the git author fields.

## While writing

- Read secrets from environment variables or the host's secret store. Commit an `.env.example` with fake values, and gitignore the real `.env`.
- Put personal settings in an untracked local file, and add it to `.gitignore` before creating it.
- Use obviously fake examples: `jane.doe@example.com`, `+1-555-0100`, `sk-FAKE-not-a-real-key`.
- Do not print a secret into chat or a log to check it. Check that it is set, not what it says.

## Before a commit or push

Run from the repo root in bash (Git Bash on Windows). `--untracked` also searches new files that are not ignored.

```bash
# email addresses
git grep -n -I --untracked -E '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}'

# common key shapes (not a complete list)
git grep -n -I --untracked -E 'sk-[A-Za-z0-9_-]{16,}|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}|BEGIN [A-Z ]*PRIVATE KEY'

# home folder paths
git grep -n -I --untracked -E '[A-Za-z]:[\\/]+Users[\\/]|/home/[a-z]|/Users/[A-Za-z]'

# assigned secrets
git grep -n -I -i --untracked -E '(api[_-]?key|secret|token|password)["'\'' ]*[:=]'
```

No output means no match for that pattern, not that the repo is clean.

For your own values (name, email, phone, username, private project names), keep one per line in a file outside the repo:

```bash
git grep -n -I -i -F --untracked -f ~/.claude/private-values.txt
```

Leave no blank lines in that file. A blank line matches everything.

Check the author fields too:

```bash
git log --all --format='%an <%ae> | %cn <%ce>' | sort -u
```

To use a different identity in one repo only:

```bash
git config user.name "<public name>"
git config user.email "<noreply address>"
```

## When you find one

1. **Search the whole project for the same value.** We found a personal email in a project's config file and also as a constant in its code. Fixing one is not enough.
   ```bash
   git grep -n -I -i -F --untracked 'jane.doe@example.com'
   ```
2. Replace each copy with an environment variable, secret or placeholder. Then search again.
3. Check history. General git behaviour: a value that was ever committed stays in history after you delete it.
   ```bash
   git log --all --oneline -S 'jane.doe@example.com'
   git log --all --oneline -i --grep='jane.doe@example.com'
   ```
   The first finds commits that added or removed it in files. The second searches commit messages.
4. Tell the owner: what kind of value, where, and whether it was pushed. Do not repeat a secret in full.
5. For a key or password that was pushed or shared, we'd advise revoking it and making a new one first. Removing it from history does not undo copies others already have.
6. Rewriting history or force-pushing needs the owner's yes.

## Before making anything public

Search for your own values again, look at screenshots and other binary files by eye (`-I` skips them), and have a reviewer that did not write the files read them. Publishing itself needs the owner's yes.

## Learned

Format: `- YYYY-MM-DD (who): what happened, what to do now`
