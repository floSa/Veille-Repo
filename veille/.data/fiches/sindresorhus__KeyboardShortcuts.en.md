# sindresorhus/KeyboardShortcuts

> **Swift package** for adding user-configurable global keyboard shortcuts to a macOS application.

## The problem
Registering a global shortcut and letting the user choose it goes through old Carbon APIs.

## What it actually does
Provides a recorder component for SwiftUI and AppKit.
Stores the choice in `UserDefaults` and reports conflicts with the system or menus.
Sandbox and Mac App Store compatible, with no permission prompt.

## How it is wired
```mermaid
flowchart TD
  N["Name.swift"] --> K["KeyboardShortcuts.swift"]
  R["Recorder.swift"] --> K
  RC["RecorderCocoa.swift"] --> K
  C["ConflictPolicy.swift"] --> K
  K --> H["HotKey.swift"]
  EX["Example MainScreen.swift"] --> R
```

## Trying it
No shell command. Add `https://github.com/sindresorhus/KeyboardShortcuts` in Swift Package Manager in Xcode, then:
```swift
KeyboardShortcuts.Recorder("Toggle Unicorn Mode:", name: .toggleUnicornMode)
```

## Cost and gotchas
Free, macOS 10.15 minimum. Avoid imposing an initial shortcut in a public application.

## What it is not
It is not a shortcuts application or a cross-platform tool.
The Caps Lock key cannot be listened to.

## Alternatives
- MASShortcut: older and mature, with more translations.

## For you
Skip, unless you are writing a native macOS application, which falls outside data work.
