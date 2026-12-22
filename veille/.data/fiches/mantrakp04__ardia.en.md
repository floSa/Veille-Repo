# mantrakp04/ardia

> A **Chromium-based macOS browser** with a sidebar inspired by Arc and Dia.

## The problem
Sidebar browsers are proprietary or drop Chrome's extensions and DevTools.

## What it actually does
Patched Chromium with Google services removed and uBlock Origin built in.
Separate profiles, split views, import from other browsers.
Encrypted sync through your iCloud Drive.

## How it is wired
```mermaid
flowchart TD
  PA["engine/patches"] --> CH["engine/chromium apply.sh"]
  CH --> EAC["engine/ardiacore"]
  EAC --> PKG["packages/ardiacore"]
  PKG --> APP["apps/browser"]
  REL["scripts/release"] --> APP
```

## Trying it
```bash
brew install mantrakp04/tap/ardia
```

## Cost and gotchas
macOS 14 and Apple Silicon only. Building the engine takes about 2 hours.
Netflix and DRM go through WebKit; a project from June 2026 with 476 open issues.

## What it is not
It is not an AI browser: parity with Dia excludes that.
No Intel, Windows or Linux version.

## Alternatives
None cited as a replacement in the README.

## For you
Worth watching if you are on a Mac, but a young browser carried by one person calls for caution with passwords.
