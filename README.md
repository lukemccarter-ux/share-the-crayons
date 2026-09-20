# share the crayons

Practical Claude skills, given away. Built by a maintenance controller who got tired of
re-explaining his job to a model every morning.

Everything here is MIT licensed, free, and does not ask for your email.

## Why this exists

I keep a folder of plain text files that Claude reads at the start of a session: who I work with,
what I am accountable for, how I want things written. It saves me from rebuilding the same
context every time I open a new chat.

The folder syncs between two machines. One spring the sync quietly stopped. No error, no
warning. Every file was still there, readable and plausible and increasingly out of date. It
went unnoticed for three months. I caught it because I had written a four-line freshness check.

The skills in this repo are that setup with every name removed, plus the interview that builds
you your own.

## What is in the box

### context-vault

Two skills that pair.

| Skill | What it does |
|---|---|
| `context-vault-starter` | Interviews you, one question at a time, then writes four plain markdown files: which copy is canonical, how you want to be worked with, who you are and who is around you, and an index. About twenty minutes. |
| `context-vault-boot` | The loading ritual for every later session. Finds the folder, runs the freshness check, loads only what the question needs, and states in one line what it loaded. |

The three ideas underneath, which you can adopt without installing anything:

1. **Decide which copy is canonical, and write it down.** Notes in two places disagree silently.
2. **Check freshness before you trust the folder.** Sync clients fail quietly.
3. **Label anything that is not real yet.** `built`, `designed`, `idea`. Only the first is
   evidence.

## Install

In Claude Code:

```
/plugin marketplace add lukemccarter-ux/share-the-crayons
/plugin install context-vault@share-the-crayons
```

Then, in a fresh session, say "set up my context vault" and answer the questions.

Not using Claude Code? The skill files are plain markdown. Open
`plugins/context-vault/skills/context-vault-starter/SKILL.md`, read it, and paste it into a
conversation. It works fine that way, and you will understand your own setup better for having
read it.

## What is deliberately not here

Nothing from my employer. No system names, no colleagues, no folder IDs, no keys. The one
reference to my day job is that I run maintenance for an industrial recycling operation, which
is the credential and nothing more. `NEVER-PUBLISH.md` is the checklist I run before every push;
you are welcome to it.

## Contributing

Open an issue if a skill misfires, or a pull request if you have made it better. Keep it
generic: the test for anything in this repo is "delete every proper noun; is it still useful?"

## Who

Luke McCarter, Milton, Ontario. [philomath.is](https://philomath.is)
