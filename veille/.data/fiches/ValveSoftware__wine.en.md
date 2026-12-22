# ValveSoftware/wine

> Compatibility **layer** that runs Windows programs on Unix, here in Valve's repository.

## The problem
Some software only exists for Windows.
Without compatibility, you need a virtual machine or dual boot.

## What it actually does
Loads Windows executables and implements the Windows API on top of Unix, X11 or Mac.
The Winelib library also lets you port Windows code natively.
Provides basic programs such as Notepad.

## How it is wired
```mermaid
flowchart TD
  LO["loader"] --> NT["dlls/ntdll"]
  NT --> SE["server"]
  U["dlls/user32"] --> NT
  SH["dlls/shell32"] --> U
  PR["programs"] --> U
  WI["tools/widl"] --> IN["include"]
```

## Trying it
```bash
./configure
make
./wine notepad
```

## Cost and gotchas
Free. Building with X11 headers, make, flex and bison, and 32-bit libraries on 64-bit.
Uninstall an existing Wine before `make install`.

## What it is not
Not a virtual machine. Some programs crash.
The README is Wine's and does not say what Valve changes.

## Alternatives
None named in the README.

## For you
Skip: for everyday use, Wine comes from your distribution; building this fork adds nothing to data work.
