# victornpb/undiscord

> **Browser script** that bulk-deletes Discord messages.

## The problem
Discord offers no bulk deletion of your own message history.

## What it actually does
A userscript assembled by Rollup from modules.
Adds an interface to the page, retrieves the identifiers and lets you pick messages.
Walks through and then deletes the messages while keeping a log.

## How it is wired
```mermaid
flowchart TD
  RC["rollup.config.mjs"] --> US["deleteDiscordMessages.user.js"]
  IDX["src/index.js"] --> UI["undiscord-ui.js"]
  IDX --> CORE["undiscord-core.js"]
  UI --> IDS["getIds.js"]
  UI --> MP["messagePicker.js"]
  CORE --> LOG["log.js"]
```

## Trying it
No command documented in the provided README; it points to the wiki for installation.

## Cost and gotchas
Free. It handles the authentication token: never share it. Automating a user account runs into Discord's rules on self-bots, with a risk to the account.

## What it is not
It is neither an official tool nor a Discord bot.
Deletion is permanent.

## Alternatives
None named in the README.

## For you
Skip: personal use with a risk to the account, with no technical value for data or MLOps.
