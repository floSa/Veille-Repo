# PuruVJ/macos-web

> **Web reproduction** of the macOS desktop in Svelte, a personal demo project.

## The problem
No business need: the author wanted to recreate the macOS desktop without owning a Mac.

## What it actually does
Imitates the Monterey desktop in the browser: dock, top bar, windows and a few applications.
Written in Svelte with Vite and SCSS, without a component library.

## How it is wired
Diagram derived from the code architecture.
```mermaid
flowchart TD
  M["main.ts"] --> D["Desktop"]
  D --> W["fenêtres"]
  D --> DK["Dock"]
  D --> TB["TopBar"]
  W --> APP["applications"]
  APP --> ST["src/state"]
  CFG["src/configs"] --> DK
```

## Trying it
No command documented. The demo is on macos-web.app.

## Cost and gotchas
Free under MIT.

## What it is not
It is not an operating system or a macOS emulation, only its appearance.

## Alternatives
- PuruVJ/macos-preact: the old version in Preact.

## For you
Skip, since it is a front-end showcase with no function useful to data work.
