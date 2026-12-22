# BewlyBewly/BewlyBewly

> **Browser extension that redesigns the Bilibili interface, now archived.**

## The problem
Bilibili's original interface is considered cluttered.
The native settings do not allow rethinking it.

## What it actually does
Replaces the home page and several pages with an interface inspired by YouTube and visionOS.
Written in Vue from the vitesse-webext template, for Chrome, Edge and Firefox.
Dark mode only covers the common pages.

## How it is wired
```mermaid
flowchart TD
  MAN["src/manifest.ts"] --> BG["background/index.ts"]
  MAN --> CS["contentScripts/index.ts"]
  CS --> APP["App.vue"]
  APP --> HOME["Home.vue"]
  HOME --> API["utils/api.ts"]
  API --> MSG["messageListeners"]
```

## Trying it
No command documented in the README: install from the stores or load `extension.zip` in developer mode.

## Cost and gotchas
The "tabs" permission triggers a warning about history, which the README says it does not exploit.
No more fixes to expect.

## What it is not
Not an improvement of features: mostly of appearance.
The Safari version (BLBewly) is not maintained by the project.

## Alternatives
- the1812/Bilibili-Evolved: cited as a source of features, preferable for a Bilibili tweaking tool.

## For you
Skip it: archived and limited to Bilibili, of no interest for data.
