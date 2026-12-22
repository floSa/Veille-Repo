# Sjj1024/PakePlus

> **Web page wrapper** into desktop and mobile applications, built on Tauri.

## The problem
Turning a site or a Vue or React build into an application requires a full native environment.

## What it actually does
It loads a page in a Tauri window and injects custom JavaScript into it.
Compilation goes through GitHub Actions with a token, or locally.
It also accepts a static `dist` folder and exposes system APIs.

## How it is wired
```mermaid
flowchart TD
  TC["tauri.conf.json"] --> LB["src-tauri/src/lib.rs"]
  CJ["custom.js"] --> LB
  LB --> CM["command/cmds.rs"]
  SC["scripts/ppconfig.json"] --> TC
  FL["fastlane/Fastfile"] --> SC
```

## Trying it
```bash
pnpm i
pnpm run dev
pnpm run build
```

## Cost and gotchas
The GitHub token requires broad permissions and the build repo is public.
Unsigned applications on macOS: you have to lift the quarantine by hand.

## What it is not
The front-end code is no longer published as open source.
The README restricts packaging to personal use, and adds a star to the project in your name.

## Alternatives
No alternative repo named in the README.

## For you
Keep an eye on it: convenient for wrapping a web demo, but the token permissions and unpublished code hold back adoption.
