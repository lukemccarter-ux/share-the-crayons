---
updated: YYYY-MM-DD
---

# Index

What each file holds and when a session should load it. A session loads `_precedence.md` first,
runs the freshness check, then loads only the file the question needs.

| File | Holds | Load when |
|---|---|---|
| `_precedence.md` | Which copy is canonical; freshness check; never-write list | Always, first |
| `how-i-work.md` | Tone, format, decision style, pet peeves | Before writing anything for me |
| `who-i-am.md` | Role, people, projects with state tags, background | Any question about my work or life |
| `index.md` | This file | When deciding what to load |

## Reference folders (not loaded, only pointed at)

| Folder | What is there |
|---|---|
| <e.g. `old-notes/`> | <e.g. Pre-vault notes. Unreliable; check dates before citing.> |

## Adding a file

When a topic keeps coming up and does not fit the files above, add one file for it, add a row
here, and give it a "load when" that fires on the kind of question, not just the topic.
