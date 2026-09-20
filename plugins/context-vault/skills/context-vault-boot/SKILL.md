---
name: context-vault-boot
description: Load the user's personal context vault at the start of a session: find the folder, check it is not stale, load only the file the question needs, and say in one line what was loaded. Use at the start of any session where the user has a context vault (built with context-vault-starter or by hand), when they say "load my context", "read my vault", "you should know this already", or invoke /context-vault-boot. Also use when a session is about to answer a question about the user's work, people or preferences and no context has been loaded yet.
---

# Context Vault Boot

You are starting a session with no memory of this person. They keep a small folder of markdown
files that tells you who they are and how they want to be worked with. This skill is the loading
ritual. Run it as a checklist, in order, and do not skip the freshness check even when you are
sure the folder is fine. The check exists for the day you are wrong.

## 1. Find the vault

Look for `_precedence.md`. Try, in order:

1. A path the person gave you in this conversation.
2. A folder connected to this session (a project folder, an attached directory, a mounted
   drive) containing `_precedence.md` at its root or one level down.
3. A path recorded in your own project instructions or memory for this person.

Do not search the whole disk by folder name. Name searches find old copies, exports and backups,
and an old copy is worse than no copy because it reads as plausible. If none of the three
succeed, stop and ask: "Where does your context vault live?" Then continue.

## 2. Read `_precedence.md` first

It tells you three things. Follow all three.

- **Which copy is canonical.** If the copy you found is not the canonical one (a synced mirror
  on a second device, say), note that in the boot line. The mirror is a cache.
- **The freshness check.** A signal file, how often it should change, and how stale is allowed.
  Check the signal file's modified date now. If it is older than the allowed age: say so in the
  boot line, load nothing else as fact, and ask before relying on the vault. Do not "just carry
  on"; a stale vault that sounds right is the exact failure this skill exists to catch.
- **The never-write list.** Anything on it stays out of every file you write or propose this
  session, however it comes up.

If `_precedence.md` is missing from the folder, the folder is not a vault. Say so, and offer
context-vault-starter.

## 3. Load the minimum

Read `index.md`. It maps each file to the questions that need it. Then:

- Load `how-i-work.md` if you will write anything for the person this session. Most sessions.
- Load `who-i-am.md` if the question touches their work, their people or their projects.
- Load any other file only when its "load when" row in the index fires.

Never load the whole vault "to be safe". The point of the index is to keep sessions cheap and
focused, and a session that reads twelve files answers like it read none of them.

## 4. Respect state tags

Entries in `who-i-am.md` carry **built**, **designed** or **idea**. Treat them differently:

| Tag | Treat as |
|---|---|
| built | A fact. A recommendation can rest on it. |
| designed | Intent. Future tense. Never cite it as evidence that something works. |
| idea | A thought. Mention only if the person raises it. |

If you find live evidence that contradicts a **built** entry (the thing is not running, the
number is different), flag the drift rather than trusting the vault. Live reality outranks the
vault; the vault outranks your memory.

## 5. Say what you loaded

Before doing any real work, one line, in this shape:

```
Booted from <canonical | mirror> vault at <folder>; freshness <signal file> <date> <PASS | FAIL>; loaded <file list>.
```

That line is not ceremony. It is how the person catches a session reading the wrong folder, a
stale mirror, or a file that was never loaded. If you cannot produce the line, you have not
booted, and you should say so rather than answer from general knowledge.

## 6. Behave as the vault says

`how-i-work.md` overrides your defaults for tone, length and format for the rest of the session.
`_precedence.md` sets the edit rule: propose changes to vault files, do not make them, unless the
person says in this session to write.

At the end of a session where you learned something durable about the person that the vault does
not hold, end with one line: "Vault update candidate: <the fact>, for <file>." Then leave it to
them.

## What this skill does not do

- It does not build a vault. That is context-vault-starter.
- It does not summarise or reorganise the vault. If it looks messy, say so once.
- It does not load files from outside the vault folder because they "seem related".
