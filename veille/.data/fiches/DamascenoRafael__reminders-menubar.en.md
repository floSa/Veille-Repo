# DamascenoRafael/reminders-menubar

> macOS menu bar app to manage Apple reminders.

## The problem
Viewing and adding a reminder means opening the Reminders app.

## What it actually does
Shows, creates and edits reminders, synced with Apple Reminders.
Natural-language entry of dates, lists and tags, search and a global shortcut.

## How it is wired
```mermaid
flowchart TD
  del["AppDelegate.swift"] --> views["Views/"]
  cmd["AppCommands.swift"] --> views
  views --> models["Models/"]
  views --> serv["Services/"]
  lmain["launcher main.swift"] --> del
```

## Trying it
```bash
brew install --cask reminders-menubar
```

## Cost and gotchas
Free, GPL-3.0. macOS 12 or later, permission to access reminders must be granted.

## What it is not
Not a standalone task manager.
Nothing outside macOS.

## Alternatives
No alternative named in the README.

## For you
Skip it: a personal Mac utility, unrelated to data.
