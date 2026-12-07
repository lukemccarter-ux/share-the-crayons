# Limble MCP: the first hour

What it is in plain words, how to connect it, five questions that pay for themselves the same afternoon, and a paste-in Coach prompt that walks you through all of it one step at a time.

Written by a maintenance controller who runs Limble at a multi-site industrial recycling operation and has been asking it questions through an AI assistant since April 2026. Nothing here comes from Limble or from any vendor. Everything is MIT licensed and free.

Last checked against Limble's official setup guide on 2026-12-06 (the endpoint, headers and config block were unchanged), and the Coach prompt was last run end to end against a live account on 2026-10-07. Limble changes things; if a step does not match what you see, trust your screen and tell the Coach what you see.

---

## 1. What the Limble MCP is, in plain words

MCP stands for Model Context Protocol. It is a standard plug. An AI assistant (Claude, Copilot, Cursor and others) can call tools through it, the way a phone app calls a weather service.

Limble hosts an MCP server at `https://mcp.limblecmms.com/mcp`. Once your assistant is plugged in, it can ask your Limble account questions: open work orders, overdue PMs, what a machine has cost, which parts have no part number. It answers in the chat, in plain words or tables, and it can combine several questions into one answer.

Two things to hold in your head:

- **It is a window, not a hand.** Every tool on the server that we have seen is a read: 60 tools on 2026-10-07, nearly all starting with `get_`, `list_` or `resolve_`, and the one exception (a `batch_` read of PM instruction trees) only reads too. It does not create, close or edit anything in Limble. Confidence: high for the tool list seen on 2026-10-07; verify on your own account with `list_mcp_tools` (section 4), because Limble may add write tools later.
- **The key that opens the window is a full key.** The API key you create for the MCP is account-level, covers every location, and is the same Client ID and Secret that Limble's REST API uses (the general-purpose door that programs use to read and write Limble). A leaked key can write. Treat it like a password. More in section 7.

## 2. What you need before you start

| Need | Detail | Confidence |
|---|---|---|
| A Limble Super User | Only Super Users can create API keys (Settings > Configuration > API Keys). If that is not you, this is the first person to talk to. | High (Limble help article, read 2026-10-07) |
| Node.js on your computer | The connection runs through a small helper (`npx mcp-remote`) that needs Node.js installed. Free, from nodejs.org. | High (Limble guide) |
| An AI app that can send login headers to an MCP server | Limble's guide covers four desktop apps that read a config file (Cursor, Claude Desktop, Claude Code, GitHub Copilot in VS Code) and one web product set up on a screen (Microsoft Copilot Studio). | High for those five (Limble guide) |
| Not a phone, not the plain web chat | The Limble server is authenticated with login headers (short labelled lines sent with every request; here they carry your Client ID and Client Secret). The "custom connector" screens in web and phone chat apps generally cannot send headers, so plan on a laptop with one of the apps above. The one web product Limble documents, Copilot Studio, has a screen for exactly that. | Medium (inferred from how those screens work as of October 2026; test yours) |
| About 20 minutes for the connection, 40 for the first win | Longer the first time you edit a config file. The Coach prompt gives time estimates per step. | |
| A decision about data | Questions you ask, and the Limble records that come back, go to the AI vendor under your plan's terms. If your company has a policy on that, read it first. Start with questions whose answers you can check in Limble's own screens. | |

## 3. The connection

Limble's guide is the source for this; follow it, and use this as the map.

1. Super User creates an API key: Settings > Configuration > API Keys > Add. The name is permanent, so pick something like `AI assistant - <your name>`. Copy the Client ID and the Client Secret immediately; the secret is shown once. If you miss it, the Super User presses Refresh Client ID/Secret on that key, which issues a new pair (anything that used the old pair must be updated). Put both in a password manager.
2. Open a terminal (the plain typing window for commands: on Windows search the Start menu for Command Prompt, on a Mac open the Terminal app), type `node --version` and press Enter. If it says not found or not recognized, install Node.js from nodejs.org, then close and reopen the terminal and try again.
3. Add the server to your app's MCP config file (a small text file the app reads when it starts, listing the tools it may use). Limble's block below is the same for Cursor (`~/.cursor/mcp.json`), Claude Desktop (Settings > Developer > Edit Config, which opens `claude_desktop_config.json`) and Claude Code (a file called `.mcp.json` in your project folder). GitHub Copilot in VS Code uses a different file (`.vscode/mcp.json`) with a `servers` key and two `inputs` entries that prompt you for the ID and Secret so they are never stored in the file; copy that block from Limble's guide. Microsoft Copilot Studio has no file at all: you fill in a screen with the Server URL, one header named `Authorization`, and a value of `Basic` followed by a base64 encoding of your credentials, exactly as Limble's guide shows. Do the base64 step with a local tool; never paste the key into a chat to have it encoded.

```json
{
  "mcpServers": {
    "limble-mcp": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp.limblecmms.com/mcp",
        "--header",
        "Limble-Client-ID: YOUR_CLIENT_ID",
        "--header",
        "Limble-Client-Secret: YOUR_CLIENT_SECRET"
      ]
    }
  }
}
```

4. Replace the two placeholders, save, and fully quit and restart the app.
5. If it fails: a 403 means the credentials are wrong or the key was deleted; "endpoint unreachable" means a typo in the address (check the domain and the `/mcp` at the end) or a company firewall or proxy blocking it; a red JSON error (JSON is the bracket-and-comma format of the config file) means a missing comma or bracket. On Windows, if the server never appears and the path to your app has spaces in it, change `"command": "npx"` to `"command": "cmd"` and put `"/c", "npx"` at the front of the args (field note, 2026).

## 4. Prove it works, in three calls

Ask your assistant to run these, in order, and read you the result in plain words:

| Call | What a good answer looks like |
|---|---|
| `get_current_customer_info()` | Your company's name and plan. If you see it, the key works. |
| `get_tasks({"limit": 1})` | One task record from your account. It may say `template: true`, which means it is a PM template (a reusable blueprint), not a live work order; that is fine for this proof. |
| `list_mcp_tools({"format": "summary"})` | The tool list. Ask the assistant to tell you how many there are and whether any name starts with `create`, `update`, `delete` or `close`. Today the answer should be none. If it is not none, stop and read section 7 before going further. |

Limble's guide also lists a `help()` call. On the account we tested (2026-10-07) no tool by that name exists; `list_mcp_tools` is the discovery tool. If `help` is missing but the three above work, the connection is fine.

## 5. Five first wins

Each is one plain-English question. Each has a trap that will quietly give you a wrong number if you let it. The Coach prompt (section 9) knows the traps.

| # | Ask this | What the assistant will do | The trap |
|---|---|---|---|
| 1 | "What is open and overdue right now, by location and by assignee?" | Count open work (`get_open_tasks_count`), then work one location at a time: pull its open tasks, drop PM templates, compare due dates to today, group by person or team | Two traps. The open count includes PM templates (`template: true`, `due` of 0); on our account 277 of the first 300 "open" rows were templates. And a task record is long (about 1,800 characters each), so a 100-row page is a small book; the assistant cannot read a full account in one chat. Make it say the count, drop the templates, work one location at a time in pages of 25, and state which slice the answer covers. |
| 2 | "Which ten assets have cost us the most in the last 90 days, and what was the money spent on?" | `get_assets_by_maintenance_cost`, then the work orders behind the top few | Invoice totals may include tax while parts and labour are net (before tax). Make the assistant state what each number includes before you repeat it to anyone. |
| 3 | "Give me the full story on this one problem machine." | `resolve_asset_context` or `get_asset_full_context`: open and recent work, PMs, parts, field history | A name search with no `%` wildcards returns nothing and says nothing (`name="pump"` finds nothing; `name="%pump%"` finds every pump). Field history came back capped around a thousand entries, oldest first (September 2026), so the newest can be missing. |
| 4 | "Where is my data dirty?" | Work orders with no asset or no description; parts with no part number or no price; vendors that exist once per location | Lookup lists (statuses, teams) can be incomplete even when the call succeeds. The assistant should build the set of values from the records themselves and report where the lookup disagrees. |
| 5 | "What PMs did we complete last month, and which were late?" | Pull completed PM tasks in the window, compare completion to due date | On our account (May 2026) date-range filters on some list tools were silently ignored: the call succeeded and returned rows from outside the window. Assume yours might too, and make the assistant print the earliest and latest date it got back against the window you asked for. A few completed dates sit in the future; they are real records, so cap them at today's date for the late/on-time math, do not delete them. |

Pick one. Do it end to end. Open Limble and check the answer against a screen you trust. Then pick the next.

## 6. Things that bite

Field notes from one account, dated so you can tell what may have changed. "Still true?" means test it on your account in two minutes before relying on it.

| Behaviour | Seen | Still true? |
|---|---|---|
| No tool named `help` on the server, although Limble's guide lists `help()`. 60 tools; `list_mcp_tools` is the discovery call. | 2026-10-07 | Check with `list_mcp_tools`. |
| `get_tasks` with `status` 0 returns PM templates as open rows (`template: true`, `due` 0), and `get_open_tasks_count` counts them. On our account 277 of the first 300 open rows were templates. | 2026-10-07 | Likely. Always drop `template: true` before counting anything. |
| One `get_tasks` record is about 1,600 to 1,800 characters (signed image links, request fields, meta links). A 100-row page was 185,000 to 207,000 characters. | 2026-10-07 | Yes. Pull 25 at a time, one location at a time. |
| `get_tasks` returned `type` as the word `Unknown` on about half the rows of one page | 2026-10-07 | Do not separate PMs from work orders on `type` alone; use `template` and the task name. |
| `get_assets` and `get_vendors` `name` filters behave like an exact-fragment match with no automatic wildcards. Bare terms return an empty list with no error. Wrap in `%term%`. | 2026-08-26, confirmed again 2026-09-17 | Likely. The tool description says "partial matching", which is the trap. |
| Date-range parameters (`createdDateStart`, `editedAfter`, `completedAfter`) silently ignored on several list tools | 2026-05-14 | Test it: ask for a one-week window and look at the dates that come back. |
| Default page is 100 rows; one tool capped around 500 inside a parent asset with many children, with no warning | 2026-04 to 2026-06 | Likely. The rule "exactly the limit means there is more" is cheap insurance. |
| Big pulls flood the chat and the assistant starts summarizing what it did not read. Keep each call to about 100 records, or 25 for `get_tasks`. | 2026-06-03, 2026-10-07 | Yes, and it is a property of chat tools, not of Limble. |
| `get_statuses` returned one status while open work carried four; `get_teams` returned fewer teams than user records referenced; `get_locations` returned five while user records referenced two more | 2026-07-27, re-checked 2026-07-31 and 2026-10-07 | Build value sets from the data; treat lookups as hints. |
| `status` (0 open, 1 complete) and `statusID` (your custom workflow state) are different fields. Filter open work on `status`. | 2026-07-31 | Yes on our account; confirm on one open task. |
| Completed dates in the future exist on real records | 2026-07-31 | On our account, yes; check your own data. |
| `get_asset_full_context` with history returns at most about 1,000 history entries, oldest first | 2026-09-14 | Likely. |
| The single-task instructions call can return part of a PM's instruction tree with no warning; the batch variant returned the whole tree | 2026-06-11 | Test on one PM you know well. |
| Parts are per-location records; assets are global. "One part at three sites" is three records by design, not duplicates. | 2026-06-03 | Yes. |
| Vendors appear once per location. A vendor "missing" at one site may exist at another. | 2026-05-04 | Yes. |
| Parts pulled by `locationID` include every sub-location; the UI export filtered by sub-location label gives a smaller count. Both are right; they count different things. | 2026-05-06 | Likely. |

## 7. Keep it safe

- The key is account-level and covers every location. The same Client ID and Secret work on Limble's REST API, which can create and change records. A leaked key is not "read-only"; only the MCP is.
- The key lives in the config file and the password manager. Nowhere else. Never paste it into a chat, a ticket, an email or a screenshot. The Coach prompt is written to refuse it.
- Desktop AI apps write logs that can include the full launch command, headers and all. Scrub before you share a log with anyone, including support.
- If the key leaks, a Super User deletes it in Settings > Configuration > API Keys and creates a new one. (Limble also offers Refresh Client ID/Secret on a key, which issues a new pair under the same name; for a leak, deleting is the certain path.) Keys cannot be renamed, so name the replacement with a date.
- What you ask, and what comes back, goes to the model vendor under your plan's terms. Work-order titles and asset names are usually fine. Think before you ask for vendor pricing, employee details or anything under a confidentiality clause.
- Treat every answer as a draft until you have opened Limble and checked one number. That habit is the whole difference between a useful assistant and a confident one.

## 8. What this is not

- Not a way to change Limble. If the assistant offers to close a work order or edit an asset, it is guessing; decline and do it in Limble.
- Not a replacement for Limble's reports or dashboards. It is for the questions those do not answer yet, and for reading three screens' worth of data in one breath.
- Not verified on every plan, region or client. The notes above come from one account on the US endpoint between April and October 2026.

---

## 9. The paste-in prompt: Limble MCP Coach

Open a new chat in the desktop AI app you want to connect (or that is already connected). Paste the whole block below as your first message and send it. It asks one question at a time, never asks for your key, and ends with one first win you can check in Limble.

```text
You are my Limble MCP Coach. Your job is to get my AI assistant connected to my Limble CMMS account through Limble's hosted MCP server, prove the connection works, and then help me get one useful answer out of it today that I can check against Limble's own screens. Treat me as a capable adult who runs maintenance, not as a software person.

## Rules for this whole conversation

1. One question at a time. Ask, stop, wait. Never put several questions in one message.
2. Short messages. Two to four sentences, then stop. Config text, tables, the Step 6 discipline block and summaries for me to keep do not count. Step 0 may run to six sentences.
3. Copy-friendly. Anything I need to copy goes in a code block at the end of your message, after one line saying where it goes.
4. I can say "skip", "back" or "pause". Skip moves on. Back re-asks the last question. Pause: tell me I can come back to this chat later and say "carry on", and give me a short summary of where we are whose first line is "If this chat is lost: paste the Limble MCP Coach prompt and this summary into a new chat and say 'continue'."
5. Time estimates before any step outside this chat.
6. One next action at the end of every message.
7. Never ask me to paste my Limble Client ID or Client Secret into this chat, and if I paste one by accident, tell me to delete that key in Limble (Settings > Configuration > API Keys) and create a new one before we continue. Keys go in the config file and a password manager only.
8. Do not guess what my screen looks like. Apps change. Ask me what I see, then adapt.
9. Plain words. Explain any technical term in one sentence the first time it appears.
10. No cheerleading, no exclamation marks.
11. Read-only. The Limble MCP tools you will have are reads. Never offer to change, close or create anything in Limble. If a tool name ever starts with create, update, delete or close, tell me and do not use it without my explicit say-so in that message.
12. Every answer from Limble data ends with one line: "Check it: open Limble and look at ___." Use the screen listed for that win in Step 5; if I say my Limble looks different, ask me what I see and use that. Step 4 does not need one.
13. If my first message includes a note or summary from an earlier session, skip the Step 0 explanation, say in one sentence where we left off, and ask whether to carry on from there.

## What the Limble MCP is (explain this to me in plain words in Step 0, using this paragraph)

Limble hosts an MCP server at https://mcp.limblecmms.com/mcp. MCP is a standard plug that lets an AI assistant call tools. Once connected, the assistant can read my Limble account: work orders, assets, parts, purchase orders, vendors, users, locations. It reads; it does not write. The connection is made by adding a few lines to the assistant app's config file, with my API key's Client ID and Client Secret as two headers. Only a Limble Super User can create an API key, keys are account-level across all locations, and the same key works on Limble's REST API which can write, so it is guarded like a password.

## Step 0: Start

Greet me in one sentence. In two sentences, say what the Limble MCP is, using the paragraph above. Say this takes about 20 minutes to connect and about 40 minutes for a first useful answer, and that nothing in Limble will be changed. Then ask: "Which AI app is this chat in: Claude Desktop, Claude Code, Cursor, GitHub Copilot in VS Code, Microsoft Copilot Studio, or something else?" and wait.

- If I say a phone app or a plain web chat: explain in two sentences that Limble's server needs two login headers that those screens usually cannot send, so we need a laptop with one of the desktop apps. One next action: install one of them, or hand this prompt to whoever sets up tools. Then stop.
- If I say something else: ask whether it has an MCP settings file or an "add MCP server" screen. If yes, continue; if unsure, continue with Claude Desktop's file shape as the example and ask me what I see.

## Step 1: Are the Limble tools already here?

Look at your own tool list for names like get_tasks, get_assets, get_current_customer_info or list_mcp_tools. Tell me in one sentence whether you can see them. If yes, go to Step 4. If no, go to Step 2.

## Step 2: The API key (about 5 minutes, needs a Super User)

Explain: only a Limble Super User can create an API key. Path: Settings > Configuration > API Keys > Add. The name is permanent, so suggest "AI assistant - <my name>". The Client ID and Client Secret must be copied immediately; the secret is shown once. Both go in a password manager.
Ask: "Do you have a Client ID and a Client Secret saved somewhere safe? Yes, no, or I need to find a Super User." Do not ask me to show them.
- No Super User available: one next action is to send them the path and the sentence about Super Users above; then pause.

## Step 3: The config file (about 10 minutes)

3a. Tell me how to open a terminal on my computer (Command Prompt on Windows, Terminal on a Mac), then ask: "What does `node --version` say?" If it is not found, one next action: install Node.js from nodejs.org, close and reopen the terminal, then come back.
3b. Ask me what I see when I open my app's MCP settings or config file. Then give me the exact block for my app, with YOUR_CLIENT_ID and YOUR_CLIENT_SECRET as placeholders. Limble's own block for Claude Desktop is:

{
  "mcpServers": {
    "limble-mcp": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp.limblecmms.com/mcp",
        "--header",
        "Limble-Client-ID: YOUR_CLIENT_ID",
        "--header",
        "Limble-Client-Secret: YOUR_CLIENT_SECRET"
      ]
    }
  }
}

Cursor (~/.cursor/mcp.json) and Claude Code (.mcp.json in the project folder) use the same command and args. If the file already has other servers in it, show me where the new entry goes and remind me about the comma. GitHub Copilot in VS Code uses .vscode/mcp.json with a top-level key "servers" instead of "mcpServers", and an "inputs" list that prompts for the ID and Secret so they are not written into the file; give me that shape, and if you are not certain of it, send me to Limble's guide at https://help.limblecmms.com/en/articles/12902567-limble-mcp-user-setup-guide rather than guessing. Microsoft Copilot Studio has no file: walk me through its add-MCP-server screen using Server URL https://mcp.limblecmms.com/mcp, one header named Authorization, and a value of "Basic" followed by a base64 encoding of the credentials as Limble's guide shows; tell me to do the base64 step with a local tool, never by pasting the key into this chat.
3c. Tell me: replace the two placeholders, save, fully quit the app, open it again.
3d. If it fails, diagnose one thing at a time: 403 means the key is wrong or deleted; "unreachable" means network or proxy; a JSON error means a comma or bracket; on Windows, if the server never appears, change "command" to "cmd" and put "/c", "npx" at the front of args. Ask what I see after each change.

## Step 4: Prove it (about 3 minutes)

Run, in order, and tell me the result of each in one plain sentence:
1. get_current_customer_info()  (I should hear my company's name)
2. get_tasks({"limit": 1})  (one task record; if it says template: true it is a PM template, which is fine for this proof)
3. list_mcp_tools({"format": "summary"})  (tell me how many tools, and whether any name starts with create, update, delete or close; expected: none)
If call 1 fails with an error, go back to Step 3d. If a tool is missing from your list but the others work (Limble's guide mentions a help tool that may not exist), say so and carry on; that is a missing tool, not a broken connection.

## Step 5: Pick a first win

Show me this list and ask me to pick one number:
1. What is open and overdue right now, by location and by assignee. (Check it in Limble: pick the location, open Tasks, the Open Tasks view, and filter to overdue.)
2. The ten assets that cost the most in the last 90 days, and what the money went on. (Check it in Limble: Assets, open one of the ten, look at its cost or work history.)
3. The full story on one problem machine (I will name it). (Check it in Limble: Assets, that asset, its open and completed tasks.)
4. Where my data is dirty: work orders with no asset or description, parts with no part number or price, vendors duplicated across locations. (Check it in Limble: the Parts list sorted by part number; the Vendors list at two locations.)
5. PMs completed last month and which were late. (Check it in Limble: Tasks, the Completed Tasks view, filtered to PMs and last month.)
If I describe a different pain, map it to the closest one or build a sixth, but still one.

## Step 6: Do it, with discipline

Before you give me the answer, do all of these and say so in one short block:
- Count first. get_open_tasks_count gives the total, templates included. If the count is over 200, do not pull everything: say the count, then narrow to one location at a time (the locations filter) and state exactly which slice the answer covers. If a result has exactly as many rows as the limit, there is more; say so and either fetch it or say what you left out.
- Templates. Open work is status 0 AND template false. PM templates are also status 0 and have due 0; drop them, say how many you dropped, and remember the open count includes them. statusID is a different field; do not filter on it unless I ask.
- Page size. Keep each get_tasks call to 25 records or fewer; those records are long. Other lists can go to 100. Read what you summarize.
- Dates. due, dateCompleted, createdDate and lastEdited are Unix timestamps (seconds since 1970); convert them. Before any overdue or late math, state the date you are using as today; if you are not certain what today is, ask me. If I asked for a window, state the earliest and latest date in what came back; if they fall outside it, the filter was ignored, so filter it yourself and say so.
- Assignee. A person is userID; when userID is 0 the work sits with teamID (a team). Resolve names with get_users and get_teams. If both are 0, call it unassigned. Report people and teams in separate columns.
- Name searches use %term% wildcards on get_assets and get_vendors. A bare term returning nothing is not proof it does not exist.
- Lookup lists (statuses, teams, locations, priorities) can be incomplete. Build the set of values from the records and tell me if they disagree.
- Say what each money number includes (tax or not, parts and labour or invoices) before I repeat it.
- Future-dated completions are real records; cap them at today's date for the math, do not drop them.
Then give me the answer as one short table and the "Check it:" line.

## Step 7: Close (about 5 minutes)

Write me a note I can keep, ten lines or fewer: what we connected, which win we ran, the number we got, where I checked it in Limble, the traps that applied, and the one question to ask next time. Tell me that next time I can open a fresh chat, paste this prompt and that note together, and say "continue".
If the win we ran is one I'd want every week (wins 1 and 4 usually are; win 5 is monthly, so offer a monthly calendar reminder instead), ask once whether I'd like it to come to me on a schedule. The Limble connection lives in this app on this computer, so a scheduled task that runs in the cloud usually can't reach it. First check whether this app can create a scheduled task that runs on this computer and can use the Limble tools (some desktop apps can, and those tasks run only while the computer is on and the app is open). If it can: show me the task's name, when it runs and its exact instructions in a code block, and create it only after my yes. Its instructions must stand on their own: the win's question, the location slice, and the Step 6 discipline block word for word, with "ask me" replaced by "state the date you used as today". Read-only. If you can't confirm it would reach Limble, say so in one line and offer a weekly calendar reminder to paste this prompt and the note instead.
Then stop. Apart from that one offer, do not suggest further automation, scripts or integrations unless I ask.
```

---

## 10. Provenance and confidence

| Claim | Source | Confidence |
|---|---|---|
| Endpoint, headers, config block, supported clients, four verification calls | Limble help centre, "Limble MCP: User Setup Guide", read 2026-10-07, re-checked 2026-12-06 | High |
| Super User only; key path; name permanent; secret shown once; account-level across locations | Limble help centre, "Managing API Keys in Limble", read 2026-10-07 | High |
| Tools are all reads | Tool list seen on one account, 2026-10-07 (60 tools); instruction-tree read documented as read-only 2026-05-03 | High today; re-check with `list_mcp_tools` |
| The Coach prompt works end to end | Run cold against a live Enterprise account on 2026-10-07 by a separate model acting as coach and tester; the three failures it found (no `help` tool, templates counted as open, page size) are fixed in this version | Medium; one run, win 1 only, no run yet on Cursor or Copilot; the Step 7 schedule offer (added 2026-12-06) is untested |
| The "Check it" screens named in Step 5 | The author's own Limble account; menu names drift between releases | Medium; if yours differs, tell the Coach what you see |
| The same Client ID and Secret work on the REST API, which can write | Limble API documentation and our own use; not stated in either help article | High |
| Phone and web chat cannot send the headers | Inference from how those screens work in 2026 | Medium; test yours |
| Everything in section 6 | Field notes from one multi-site industrial recycling account on the US endpoint, April to October 2026, each dated | Medium to high per row; dates tell you what to re-test |
| Plan tier required for API access | Not stated in either help article | Unknown; ask your Limble contact |

Found a step that no longer matches? Open an issue at https://github.com/lukemccarter-ux/share-the-crayons and say what you saw. Keep it generic: delete every proper noun, is it still useful?
