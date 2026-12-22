# Stengo/DeskPad

> **macOS virtual display shown in a window, to share a readable workspace.**

## The problem
Sharing a whole very large screen makes the content unreadable for an audience with a smaller screen.

## What it actually does
Creates a virtual monitor and mirrors it in the application window, which you share in a video call.
macOS treats it as a plugged-in display, and the resolution is set in system preferences.
The title bar turns blue when the mouse moves over the virtual screen.

## How it is wired
```mermaid
flowchart TD
  main["main.swift"] --> ad["AppDelegate.swift"]
  ad --> store["Store.swift"]
  store --> mw["SideEffectsMiddleware.swift"]
  mw --> scr["ScreenConfigurationSideEffect.swift"]
  mw --> mouse["MouseLocationSideEffect.swift"]
  store --> view["ScreenViewController.swift"]
```

## Trying it
```bash
brew install --cask deskpad
```

## Cost and gotchas
Free under MIT, macOS only.
The virtual display relies on a private API header (`CGVirtualDisplayPrivate.h`), which a system update can break.

## What it is not
Not a recording or video-conferencing tool: it only provides the window to share.

## Alternatives
No alternative named in the README.

## For you
Worth keeping at hand if you give demos on a large Mac screen; unrelated to data beyond that convenience.
