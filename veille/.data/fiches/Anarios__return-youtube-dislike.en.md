# Anarios/return-youtube-dislike

> **Browser extension that brings back a YouTube dislike counter, partly estimated.**

## The problem
YouTube removed the public dislike counter, which takes away a quality signal before watching.

## What it actually does
The content script reads the page, requests the votes from the project's API and draws the bar and buttons. The figures combine data collected before the removal with extrapolations from the extension's users. Available for Chrome, Firefox and as a userscript.

## How it is wired
```mermaid
flowchart TD
  MAN["manifest-chrome.json"] --> CS["ryd.content-script.js"]
  MAN --> BG["ryd.background.js"]
  CS --> BAR["bar.js"]
  CS --> BTN["buttons.js"]
  BG --> V["vote-client.js"]
  US["userscript-entry.js"] --> V
```

## Trying it
No command documented in the README.

## Cost and gotchas
The public API is limited to 100 requests per minute and 10,000 per day, with mandatory attribution.

## What it is not
Not YouTube's real counter: these are estimates. The extension also feeds the service with usage data.

## Alternatives
None named in the README.

## For you
Browsing comfort with no technical significance; the API could serve an analysis, but the estimated values bias any result.
