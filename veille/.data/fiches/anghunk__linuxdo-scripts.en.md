# anghunk/linuxdo-scripts

> **Browser extension that enhances the LinuxDo forum, with AI helpers.**

## The problem
The forum's interface lacks comfort and reading tools.
Regular members want to add them.

## What it actually does
A Vue extension built with WXT, which injects its interface into the pages.
Settings stored in IndexedDB, sharing, bookmarks and popup.
Available for Chrome and Firefox.

## How it is wired
```mermaid
flowchart TD
  wxt["wxt.config.ts"] --> cont["content.js"]
  wxt --> bg["background.ts"]
  cont --> app["App.vue"]
  app --> set["SettingComponents"]
  set --> db["indexedDBStorage.js"]
  bg --> pop["PopupViews"]
```

## Trying it
```bash
git clone https://github.com/anghunk/linuxdo-scripts.git
cd linuxdo-scripts
npm install
npm run dev
```

## Cost and gotchas
Node 22.12 for development.
The author has stopped active maintenance.

## What it is not
It is not a general-purpose tool: it targets LinuxDo and idcflare.com.
Expect no support.

## Alternatives
No alternative named in the README.

## For you
Skip: an extension for a Chinese forum, unmaintained, outside your use.
