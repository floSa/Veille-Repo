# creazy231/tools-for-autodarts

> **Browser extension** that adds features to autodarts.com for darts players.

## The problem
The official interface lacks comfort: teams, customization, streaming, announcements.

## What it actually does
Adds auto-start, local and online teams, a Discord webhook, colors, board skins, a streaming mode and zoom on the darts.
Content scripts read the websocket stream; Vue settings drive the modules and `socket/` hosts the team rooms.
Available in English, German and Dutch.

## How it is wired
```mermaid
flowchart TD
  WX["wxt.config.ts"] --> MC["match.content/index.ts"]
  WX --> LC["lobby.content/index.ts"]
  WS["websocket-capture.ts"] --> WH["websocket-helpers.ts"]
  MC --> TE["utils/teams.ts"]
  LC --> TE
  TE --> SK["socket/rooms.ts"]
  SM["SettingsModal.vue"] --> CF["useConfig.ts"]
```

## Trying it
Install from the Chrome Web Store, Firefox Add-ons or the App Store. Repository commands cited for translation:
```bash
yarn i18n:check
```

## Cost and gotchas
A community, unofficial extension: an autodarts change can break it. License not identified.

## What it is not
It is neither an autodarts product nor a dart detection system.
The Dutch translation has not been proofread by a native speaker.

## Alternatives
No alternative named in the README.

## For you
Skip it: a very specialized hobby extension, with no data or AI value.
