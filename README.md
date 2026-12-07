# share the crayons

Practical AI help, given away. Mostly for Claude; the AI Report Card works with ChatGPT and Gemini too. Built by a maintenance controller who got tired of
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

### If your AI is driving you nuts: report-card (Claude, ChatGPT or Gemini, no install)

[`start-here/report-card.md`](start-here/report-card.md). Paste it into a new chat in the AI app
you already use. It writes an honest report card on how the two of you work together: your setup,
what you use it for, how you talk to it, where you get frustrated and what is really going wrong
underneath, what it keeps having to guess, and the three changes that would help most. It asks you
nothing and changes nothing. The page at [philomath.is/report-card](https://philomath.is/report-card/)
has the steps for each app and, when it is open, a free second-opinion review by email.

### Start here: setup-coach (no install, works in the Claude app)

One prompt. Open [`start-here/setup-coach.md`](start-here/setup-coach.md), use the copy button
at the top of the file, paste it into a new chat in the Claude app (web, desktop or phone), and
send. It interviews you one question at a time, then helps you set up three layers:

| Layer | Where it lives | What it does |
|---|---|---|
| Always-on rules | Claude's Settings | How you want to be worked with, plus the few facts you're tired of re-explaining, in every chat, every project, every device |
| One hub | A Google Drive folder, a Notion page, or a Claude project | "Who I am", "How I work" and an Inbox. The one true copy of your notes |
| A door sign on each project | Each project's instructions | Three lines: what this project is for, and "the important stuff lives in the hub" |

About an hour, in two parts, and you can stop and pick it up later. Anything worth keeping,
from any project, lands in the same inbox. Once a week the sort comes to you: on a paid plan
with a Google Drive or Notion hub, a scheduled task lays out where each item belongs, and
nothing moves until you say go; otherwise a calendar or phone reminder. Nothing is saved or moved without you
seeing it first.

Every prompt here does the same with anything meant to repeat: it offers to make it a
scheduled task where your Claude can run one, shows you exactly what the task will do before
creating it, and falls back to a plain reminder where it can't.

Already ran an earlier version that made a Hub project? Paste it into a new chat inside that
project and it upgrades you.

### Then: check-up (a few weeks later, and about monthly after that)

[`start-here/check-up.md`](start-here/check-up.md). Paste it into a new chat inside one of your
everyday projects. It tests that the three layers still work, fixes what doesn't, one step at a
time, and only when everything passes offers exactly one next step: first the weekly sort (on a
schedule if your plan allows), then a first Skill for something you ask Claude to do the same
way every week, then one more connection if you need it. It keeps a short log in your hub so the
next check-up knows where you are. Nothing new is offered while anything is broken.

### For Limble users: limble-mcp-first-hour (guide plus paste-in prompt, no install)

[`start-here/limble-mcp-first-hour.md`](start-here/limble-mcp-first-hour.md). If you run
Limble CMMS and want an AI assistant to answer questions from it, this is the first hour: what
Limble's hosted MCP server is in plain words (a read-only window, not a hand), the connection in
five steps using Limble's own config block, four calls that prove it works, five first questions
that pay for themselves the same afternoon, and a dated table of the behaviours that quietly give
wrong numbers. It ends with a Coach prompt: paste it into a new chat in Claude Desktop, Cursor,
Claude Code or Copilot and it walks you through setup and your first win one question at a time.
It never asks for your API key and never offers to change anything in Limble.

Field notes, not vendor documentation. Each behaviour carries the date it was seen and a
"Still true?" column so you know what to re-test. Checked against Limble's official setup guide
on 2026-10-07.

### context-vault (for Claude Code)

Two skills that pair. Same idea as setup-coach, as plain files in a folder you own.

| Skill | What it does |
|---|---|
| `context-vault-starter` | Interviews you, one question at a time, then writes four plain markdown files: which copy is canonical, how you want to be worked with, who you are and who is around you, and an index. About twenty minutes. |
| `context-vault-boot` | The loading ritual for every later session. Finds the folder, runs the freshness check, loads only what the question needs, and states in one line what it loaded. |

### The three ideas underneath

Both tools are built on these, and you can adopt them without installing anything:

1. **Decide which copy is canonical, and write it down.** Notes in two places disagree silently.
2. **Check freshness before you trust your notes.** Sync clients fail quietly, and a note about
   you that nobody has reviewed in months is quietly wrong.
3. **Label anything that is not real yet.** `built`, `designed`, `idea` (setup-coach says
   running, planned, idea). Only the first is evidence.

## Install context-vault

In Claude Code:

```
/plugin marketplace add lukemccarter-ux/share-the-crayons
/plugin install context-vault@share-the-crayons
```

Then, in a fresh session, say "set up my context vault" and answer the questions.

Not using Claude Code? Use setup-coach above; it is built for the Claude app. The context-vault
skill files are plain markdown too, and worth reading for the reasoning behind them.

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
