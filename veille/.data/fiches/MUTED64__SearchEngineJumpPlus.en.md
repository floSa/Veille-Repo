# MUTED64/SearchEngineJumpPlus

> **Userscript** adding a bar to rerun your search on other engines.

## The problem
Comparing a query across engines means retyping it on each site.

## What it actually does
Displays jump buttons on search pages, carrying the current query.
Search from selected text elsewhere, dark mode, configurable engines.
Independent fork of iqxin's script, mostly oriented towards Chinese sites.

## How it is wired
```mermaid
flowchart TD
E["engineList.js"] --> U["searchEngineJump.user.js"]
R["rules.js"] --> U
C["GlobalStyle.css"] --> U
G["toGBK.user.js"] --> U
```

## Trying it
No commands: install it in a script manager (GreasyFork or OpenUserJS).

## Cost and gotchas
A userscript reads the pages you visit: review it before installing.
Site adaptations break when the sites change.

## What it is not
Not a search engine nor a native extension.
Documentation in Chinese.

## Alternatives
None named besides iqxin's original script.

## For you
Skip: browsing convenience unrelated to data, and no licence.
