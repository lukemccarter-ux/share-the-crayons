# Never-publish checklist

Run this before every push. It takes a minute and it is the difference between "generic skill"
and "my employer's internals with the names filed off".

## 1. The proper-noun test

Delete every proper noun in the file. Is it still useful? If not, it is context, not method,
and it stays private.

## 2. The grep

Keep a local file called `NEVER-PUBLISH.local.txt` (already in `.gitignore`) with one term per
line: your employer, your systems, your sites, colleagues' names, internal folder names, file
or folder IDs, account handles, key names. Then, from the repo root:

PowerShell:

```powershell
Get-Content NEVER-PUBLISH.local.txt | ForEach-Object {
  $t = $_.Trim(); if ($t) { Get-ChildItem -Recurse -File -Exclude "*.local.*" |
  Select-String -SimpleMatch -Pattern $t | Select-Object Path, LineNumber, Line }
}
```

bash:

```bash
grep -rniF -f NEVER-PUBLISH.local.txt --exclude="*.local.*" --exclude-dir=.git .
```

Any hit is a stop. The only acceptable output is nothing.

## 3. The example terms

This public copy ships with placeholder categories only. Your local file holds the real ones.
Categories to cover:

- Employer name and any abbreviation of it
- Product or system names used at work (CMMS, ERP, fleet tools, automation platforms by
  instance name)
- Site names and site codes
- Colleague names, first and last
- Internal folder or vault names
- Cloud file and folder IDs (long alphanumeric strings)
- API key names, environment variable names, endpoint hostnames
- Personal account handles you do not want tied to the repo
- Family members' names beyond what you have chosen to share
- Anything from a never-write list in your own vault

## 4. The story test

The README tells one story from real life. Read it once more and ask: could a colleague
identify a specific person, incident or system from it? If yes, blur it further. "A sync
failure that went unnoticed for three months" is fine. The date, the tool, the folder name and
who noticed are not.

## 5. Punctuation and provenance

Optional, but if you care about reading as a human author: search for em-dashes (the long dash
character) and replace by function. Colon to introduce, semicolon to join, hyphen for ranges.
