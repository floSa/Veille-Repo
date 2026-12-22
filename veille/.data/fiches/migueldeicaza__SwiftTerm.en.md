# migueldeicaza/SwiftTerm

> VT100/Xterm **terminal emulation library** in Swift, to embed in Apple applications.

## The problem
Writing a correct terminal emulator (Unicode, graphics, BiDi, sequences) is long and full of edge cases.

## What it actually does
A UI-independent engine, with AppKit and UIKit views, optional Metal rendering, Sixel, iTerm2 and Kitty images, search and selection.
An Embedded Swift core and a WebAssembly version exist, as well as a `termcast` tool for recording sessions.

## How it is wired
```mermaid
flowchart TD
  LP["LocalProcess.swift"] --> TM["Terminal.swift"]
  TM --> EP["EscapeSequenceParser.swift"]
  TM --> BF["Buffer.swift"]
  MV["MacTerminalView.swift"] --> TM
  IV["iOSTerminalView.swift"] --> TM
  WE["Exports.swift wasm"] --> TM
```

## Trying it
```bash
swift build
swift test
swift run termcast record output.cast
swift run termcast playback my-session.cast
```

## Cost and gotchas
Free (MIT). The README describes the 2.0 API; 1.x lives on the `v1.x` branch.
Embedded Swift requires Swift 6.2, and SSH is not provided by the core.

## What it is not
It is not a terminal application: it is the engine and the views.
The SSH connection still has to be assembled, as in the iOS example.

## Alternatives
Not documented: the README cites xterm.js and XtermSharp as origins, not as options.

## For you
Ignore unless you are developing an Apple or web application with a built-in terminal, since it does not directly serve a data or AI workflow.
