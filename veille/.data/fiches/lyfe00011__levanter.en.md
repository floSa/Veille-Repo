# lyfe00011/levanter

> Multi-session, plugin-based WhatsApp bot, with optional HTTP API and webhooks.

## The problem
Automating WhatsApp messages and moderating groups requires a layer the app does not offer.

## What it actually does
Handles several accounts, plugin commands, group moderation and media tools.
In API mode: sending text and files by URL, listing sessions, webhooks on received messages.
Replies in 11 languages.

## How it is wired
```mermaid
flowchart TD
  S["index.js"] --> C["config.js"]
  S --> CL["lib/client.js"]
  CL --> RT["lib/index.js"]
  P["plugins/"] --> RT
  API["lib/api.js"] --> CL
  CL --> DB["lib/db"]
```

## Trying it
```bash
git clone https://github.com/lyfe00011/levanter botName
cd botName
yarn install
pm2 start . --name botName --attach --time
```

## Cost and gotchas
Node 20, ffmpeg and a session identifier. One API key gives access to all sessions.
The `curl | bash` script via bit.ly cannot be checked at a glance.

## What it is not
Not the official WhatsApp API: it relies on Baileys, with a risk of the account being blocked (not mentioned in the README).
No licence.

## Alternatives
- Baileys: the underlying library, to write your own bot.
- WhatsAsena: the credited original project.

## For you
Skip it: unofficial and unlicensed, unsuited to professional use.
