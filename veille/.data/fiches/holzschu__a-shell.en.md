# holzschu/a-shell

> Unix-like terminal for iPhone and iPad, with Python, Lua and C.

## The problem
iOS offers no terminal for scripting on the device.

## What it actually does
Commands via ios_system, multiple windows, Apple Shortcuts.
C and C++ compiled to WebAssembly, `pip install` for pure Python packages.
Access to other applications' folders with `pickFolder`.

## How it is wired
```mermaid
flowchart TD
  U(("Utilisateur")) --> CV["ContentView.swift"]
  CV --> SC["SceneDelegate.swift"]
  SC --> IOS["ios_system"]
  SC --> EX["ExtraCommands.swift"]
  SH["Raccourcis"] --> IOS
  SC --> W["wasm_withWorker.js"]
```

## Trying it
```bash
git clone https://github.com/holzschu/a-shell.git
cd a-shell
git submodule update --init SwiftTerm
./downloadFrameworks.sh
```

## Cost and gotchas
Free (App Store), BSD-3-Clause. Only `a-Shell-noPython` builds from the repository; macOS and Xcode required.

## What it is not
Not a full Linux: no `fork` or sockets in WebAssembly.
No compiled Python extensions.

## Alternatives
No alternative repository named in the README.

## For you
Ignore: troubleshooting on an iPad at best, not a data work environment.
