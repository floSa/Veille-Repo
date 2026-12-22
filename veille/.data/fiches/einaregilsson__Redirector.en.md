# einaregilsson/Redirector

> Browser **extension** that redirects URLs according to regex or wildcard patterns.

## The problem
Mobile versions, AMP pages or tracking links force detours that you fix by hand.

## What it actually does
Applies redirect rules entered by the user.
An options page and a popup let you edit, import and organize them.
The README gives ready-made examples: AMP, Shorts, doubleclick tracking, DuckDuckGo shortcuts.

## How it is wired
```mermaid
flowchart TD
  A["manifest.json"] --> B["js/background.js"]
  B --> C["js/redirect.js"]
  F["redirector.html"] --> G["js/editredirect.js"]
  F --> B
  J["popup.html"] --> B
  K["build.py"] --> A
```

## Trying it
No command documented. Install the extension from the Firefox or Chrome store.

## Cost and gotchas
Free. No push since July 2025 and the README pays tribute to the late author.
Regex rules copied without review can hijack your browsing.

## What it is not
Not an ad blocker.
The Opera extension is no longer distributed.

## Alternatives
None named in the README.

## For you
Skip it: a small browsing convenience whose maintenance seems to have stopped, with no data use.
