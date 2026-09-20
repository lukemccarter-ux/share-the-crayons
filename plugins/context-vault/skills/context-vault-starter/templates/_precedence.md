---
reviewed: YYYY-MM-DD
version: 1.0
---

# Precedence: which copy is real

This file is read first, before anything else in the vault. It outranks every other file here,
including any instructions file, wherever they disagree.

## Canonical copy

The real copy of this vault lives at:

    <full path or location, e.g. "Documents/context-vault on my laptop">

Every other copy (a synced folder on another device, a cloud mirror, an export) is a cache. If a
cache and the canonical copy disagree, the canonical copy wins and the disagreement is reported,
not silently reconciled.

## Freshness check (run before trusting any copy)

Sync clients fail quietly. A folder that stopped updating looks exactly like a folder where
nothing happened. So before loading, check one thing that is supposed to change on a schedule:

    Signal file:   <file name, e.g. "weekly-report.md" or "index.md">
    Expected:      <how often it changes, e.g. "every Monday" or "whenever I edit the vault">
    Allowed age:   <how stale before the vault is untrusted, e.g. "14 days">

If the signal file is older than the allowed age: stop, say the vault may be stale, and ask
before relying on anything in it.

## Never-write list

The following never go in this vault, in any file, however they come up:

- <e.g. passwords, keys, account numbers>
- <e.g. client names>
- <e.g. anything about my family beyond first names>
- <e.g. health details, mine or anyone else's>

## Edit rule

Sessions propose changes to vault files and I apply them. Sessions do not edit vault files on
their own. Exception: I can say "write it" in a session and that one change is permitted.

## Review

Re-read this file against how I actually work every 90 days, then update `reviewed:` above. If
`reviewed:` is more than 90 days old, mention it once at boot and carry on.
