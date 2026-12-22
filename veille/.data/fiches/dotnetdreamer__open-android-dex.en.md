# dotnetdreamer/open-android-dex

> **A full desktop drawn from an Android phone, on PC, Mac, Linux or an external screen.**

## The problem
Desktop mode is reserved for certain phones, and mirroring tools only offer one window.

## What it actually does
A Tauri app installs a launcher and displays the desktop through scrcpy, with windows, taskbar and notifications.
Opens apps in separate windows, over USB or Wi-Fi.
Runs Ubuntu 24.04 and Docker without root, and browser access.

## How it is wired
```mermaid
flowchart TD
  TA["open-android-dex-tauri"] --> SC["openandroiddex-scrcpy"]
  TA --> L["openandroiddex-launcher"]
  SC --> L
  L --> LX["openandroiddex-linux"]
  L --> DK["openandroiddex-docker"]
  TA --> RM["openandroiddex-remote"]
  RM --> SG["signal server.js"]
```

## Trying it
```bash
xattr -dr com.apple.quarantine "/Applications/Open Android DeX.app"
```
Otherwise download the installer; PC use requires USB debugging.

## Cost and gotchas
Android 8 or later; allow 3 GB for Ubuntu; Docker is slow on a phone.
The macOS app is not notarized and notification access is sensitive.

## What it is not
Windows in standalone mode depend on the phone.
Not a production Docker server.

## Alternatives
- scrcpy: a simple mirror is enough if you do not want a desktop.

## For you
Worth watching: Ubuntu and Docker on an old phone open up a testing ground, but with no direct value for your models.
