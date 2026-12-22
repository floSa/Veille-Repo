# dimdenGD/OldTwitter

> **Browser extension** that brings back the old Twitter interface in place of the current one.

## The problem
Users who prefer the 2015 or 2018 interface no longer have an official option.

## What it actually does
Replaces the page with its own views and calls Twitter's APIs directly.
Removes ads and tracking, restores the reverse-chronological timeline.
Media download, translation, unfollower tracking, keyboard shortcuts.

## How it is wired
```mermaid
flowchart TD
  M["manifest.json"] --> BG["scripts/background.js"]
  M --> INJ["scripts/injection.js"]
  INJ --> API["scripts/apis.js"]
  API --> TC["scripts/tweetConstructor.js"]
  TC --> LH["layouts/home"]
  TC --> LP["layouts/profile"]
```

## Trying it
No documented command. Install from the Chrome Web Store, or load the unzipped folder via `chrome://extensions`.

## Cost and gotchas
Free, with a Twitter account. On Firefox, manual installation disappears on closing, except on Developer edition.

## What it is not
It is not an official client: a change on Twitter's side can break it, and the terms of use have to be considered.
The licence is not identified.

## Alternatives
None named in the README.

## For you
Skip it, as it is a browsing comfort and not a data collection tool.
