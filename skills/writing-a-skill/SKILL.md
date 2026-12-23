---
name: writing-a-skill
description: "Write or update a Claude Code skill so a later session finds it and can trust it. Use when the user says make a skill, save this as a skill, or remember how to do this; when a lesson or fix should carry to other sessions or projects; when adding a Learned line; or when a skill is not being picked up."
---

# Writing a skill

A skill is a folder with a `SKILL.md` file. It is how one session's lesson reaches the next one. We keep one shared folder of 48 skills, one folder per skill.

## Is it worth a skill?

Write one when the steps will be needed again and were not obvious the first time. A fact about one project that every session there needs belongs in that project's `CLAUDE.md`. A one-off does not need saving.

Check for an existing skill first. Updating one is better than having two that disagree.

## Where it goes

- All your projects: `~/.claude/skills/<name>/SKILL.md`
- One repo: `<repo>/.claude/skills/<name>/SKILL.md`

See the [official skills docs](https://code.claude.com/docs/en/skills).

## Frontmatter

```yaml
---
name: restore-database
description: "Restore Project A's database from a backup. Use when the user says restore, roll back the data, or the database is corrupted."
---
```

The descriptions are always in context. The body loads only when the skill is used. So the description decides whether the skill is ever read:

- Say what it does, then `Use when ...`.
- Use the words a person would actually type, including error text.
- Keep it short. The ones in this kit are under 600 characters. The listing cuts `description` plus `when_to_use` at 1,536 characters.
- Quote the value if it contains a colon, or the YAML may not parse.

## Body

- Write instructions Claude can act on: "Run X, check Y", not background.
- Give the reason with each rule, so a reader can judge a case the rule did not foresee.
- Include what went wrong, only if it really happened.
- Give exact commands, with `<placeholders>` for anything local.
- Mark guesses and untested steps `(unverified)`. A later session will otherwise take them as fact.
- Keep it short. The docs suggest under 500 lines. We keep ours under about 150.
- Make it work on its own. Someone may copy just this folder.
- Leave out keys, personal details and private paths.
- A skill never grants permission. Do not write "you may delete" or "you may deploy". Write what needs the owner's yes.

## Who edits it

Our rules for a shared folder:

- Each skill has an owner session.
- Any session may add one dated line under `## Learned`.
- Bigger rewrites go through the owner session, so two sessions do not rewrite it in different directions.

## Check it

1. Have a reviewer that did not write it compare the skill with its source files: commands, paths, numbers, claims. Ours does this for every new skill.
2. Start a fresh session and ask for the task in ordinary words. If the skill is not picked up, fix the description.
3. Run each command you can run safely. Mark the rest `(unverified)`.

## Skeleton

```markdown
---
name: <folder-name>
description: "<What it does>. Use when <triggers>."
---

# <Title>

<One or two lines: the problem this solves.>

## Steps

1. <action> (why: <reason>)

## Watch out for

- <mistake that happened, and what to do instead>

## Learned

- YYYY-MM-DD (who): what happened, what to do now
```

## Learned

Format: `- YYYY-MM-DD (who): what happened, what to do now`
