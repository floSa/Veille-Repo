# mikker/LeaderKey.app

> **macOS launcher** with nested key sequences, for keyboard-loving users.

## The problem
Typing an application's name is slow, and global shortcuts offer few combinations.

## What it actually does
A leader key followed by keystrokes walks a tree of shortcuts: launch an application, mute the sound, maximise a window.
Configuration in JSON or in the interface.
A `leaderkey://` URL scheme lets you drive it from scripts.

## How it is wired
```mermaid
flowchart TD
  AD["AppDelegate.swift"] --> CT["Controller.swift"]
  CT --> EV["Events.swift"]
  EV --> US["UserState.swift"]
  US --> UC["UserConfig.swift"]
  US --> CR["CommandRunner.swift"]
  UR["URLSchemeHandler.swift"] --> CT
```

## Trying it
```bash
brew install leader-key
open "leaderkey://config-reload"
```

## Cost and gotchas
Free, macOS only. Shell commands require a `PATH` exported in `~/.zshenv` or `~/.bash_profile`.

## What it is not
The author announces that Tuna replaces it and is focusing efforts there.
Not a full search-based launcher.

## Alternatives
Tuna: a full launcher by the same author, which integrates Leader Key.

## For you
Ignore: macOS workstation comfort unrelated to data, and the author has moved their effort to Tuna.
