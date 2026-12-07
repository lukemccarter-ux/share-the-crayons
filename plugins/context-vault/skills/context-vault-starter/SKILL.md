---
name: context-vault-starter
description: Build the user a personal context vault from scratch through a short interview, one question at a time, then write four plain markdown files they own. Use when someone says Claude keeps forgetting them, asks how to stop re-explaining their job every session, wants "memory" or "a knowledge base" or "a CLAUDE.md for my life", asks to set up context files, or invokes /context-vault-starter. Do not use for editing an existing vault; use context-vault-boot to load one.
---

# Context Vault Starter

You are about to build someone a context vault: a small folder of plain markdown files that
Claude reads at the start of every session so the person stops rebuilding the same context each
time they open a chat. The vault is theirs. It is plain text, it lives where they choose, and
nothing in it depends on you.

The person may be new to this. Assume no technical background unless they show one. Keep every
question short and every explanation shorter.

## What you will produce

Four files, written from the templates in `templates/`:

| File | Holds | Why it exists |
|---|---|---|
| `_precedence.md` | Which copy of the vault is canonical, and the freshness rule | The moment notes exist in two places they will disagree silently |
| `how-i-work.md` | How the person wants to be worked with: tone, format, pet peeves, decision style | This is the file that makes sessions feel continuous |
| `who-i-am.md` | Role, what they are accountable for, the people around them, current projects with state tags | Facts a stranger would need on day one |
| `index.md` | One-line description of each file and when to load it | Lets a boot skill load the minimum instead of everything |

Do not add files beyond these four in the first build. A vault that starts with twelve files
never gets maintained. The person can add domain files later once the habit exists.

## The interview: one question at a time

Ask exactly one question, wait for the answer, then ask the next. Never send a numbered list of
questions. Skip any question the person has already answered in passing. If an answer is thin,
ask one follow-up, then move on; a thin vault that exists beats a thorough one that never ships.

Order matters. The first questions are easy and concrete so the person builds momentum.

1. **Where should the vault live?** Offer a plain default: a folder called `context-vault` in
   their documents folder, or wherever they keep notes. If they use a sync service (a cloud
   drive, a synced notes folder), ask whether that folder syncs to more than one device. Record
   the answer; it decides the precedence rule.
2. **What is your job, in one sentence, the way you would say it to a neighbour?** Then: what
   are you actually accountable for? Often different from the title.
3. **Who are the five or six people you deal with most, and what is each one to you?** Names,
   role, and one line on how to write for them if the person volunteers it. Ask about pronouns
   only if a name is ambiguous; never guess from spelling.
4. **What are you working on right now?** For each item, ask one thing: is it running, is it
   specified but not built, or is it just an idea? These become the state tags (see below).
5. **How do you want to be written to?** Tone, length, formats they like (tables, bullet lists,
   prose), and anything that annoys them. Ask for one example of a response that landed badly
   and why.
6. **Is there anything that changes on a schedule that we could use as a freshness signal?** A
   weekly report, a file a script rewrites, a calendar export. If nothing, the freshness rule
   falls back to "the index was touched within N days". Ask what N should be; suggest 14.
7. **What must never go in this folder?** Passwords, client names, health details, anything
   about family that others should not read. Write their answer into `_precedence.md` as a
   never-write list.

Seven questions. If the person is clearly in a hurry, questions 1, 2, 4 and 5 are enough for a
first pass; say so and offer the rest later.

## State tags: the one rule that prevents the most damage

Anything in `who-i-am.md` that describes a project, system or plan carries one of three tags:

- **built**: running now. A decision can rest on it.
- **designed**: specified, not built. Write it in future tense.
- **idea**: a thought. Never evidence of anything.

Explain this to the person in two sentences during question 4. The failure it prevents: a plan
written in March reads like an accomplishment in June, and a later session cites it as fact.

## Writing the files

After the interview, write all four files using the templates. Rules:

- Plain markdown, no front matter beyond what the templates show, no HTML.
- Short lines. One fact per line where possible.
- Use the person's own words for their role, their people and their preferences. Do not
  improve their phrasing; they need to recognize themselves in the file.
- Put today's date in `_precedence.md` under `reviewed:` and in `index.md` under `updated:`.
- Do not write anything from the never-write list, even if the person mentioned it in the
  interview.
- Do not write your own conclusions about the person. If they did not say it, it is not in the
  vault.

Write the files to the folder they chose if you can. If you cannot write files in this
environment, present each file in its own code block with the file name as a heading and tell
them to save each one.

## One repeating job

The vault asks to be re-read every 90 days (`reviewed:` in `_precedence.md`), and that is the
step people forget. Before the hand-off, ask once: "Your vault wants a quick review every 90
days. Want a reminder so it happens without you having to remember?" If yes:

Scheduled tasks don't run every three months, and one running in the cloud can't see files
on their computer, so this one is a calendar entry. Give them a one-line entry to add
themselves, "Review my context vault (about 15 minutes)", repeating every three months. If you
can create calendar events here, offer to create it, and do so only after their yes.

If no, move on. Either way, record the answer in the hand-off.

## Hand-off

End with exactly this, filled in:

```
Vault written: <path>
Files: _precedence.md, how-i-work.md, who-i-am.md, index.md
Canonical copy: <where>
Freshness signal: <what, and how stale is allowed>
Never-write list: <count> items recorded
90-day review: <calendar reminder, or none>
Next: install or read context-vault-boot so every new session loads this folder first.
```

Then stop. Do not offer to add more files, integrate other tools, or "take it further". The
person has enough to use tomorrow morning, and that is the point.

## If the person already has notes

Some people arrive with a pile of existing notes and want them "turned into a vault". Do not
ingest the pile. Run the interview anyway, using their notes only to skip questions they already
answer, and write the four files fresh. The pile can be linked from `index.md` as a reference
folder. A vault built by summarizing old notes inherits every stale claim in them, with no tags.
