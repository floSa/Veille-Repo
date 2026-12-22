# termux/termux-x11

> **X server** for Android, a Termux companion, that displays graphical Linux applications.

## The problem
Termux provides a Linux terminal on Android, but with no graphical display. Desktop applications cannot run in it.

## What it actually does
Pairs an Android application with a Termux package, both of which must be installed.
The `termux-x11` command starts the server, then a desktop such as XFCE is displayed in the application.
Handles touch, keyboard, extra keys and several screens as separate windows.
Also works with proot or chroot.

## How it is wired
```mermaid
flowchart TD
  SH["Shell Termux"] --> CMD["CmdEntryPoint.java"]
  CMD --> APP["LorieApp.java"]
  APP --> ACT["MainActivity.java"]
  ACT --> VIEW["LorieView.java"]
  ACT --> TOUCH["TouchInputHandler.java"]
  NAT["cmdentrypoint.cpp"] --> REN["renderer.cpp"]
  REN --> OUT["InitOutput.c"]
```

## Trying it
```bash
pkg i x11-repo && pkg i termux-x11-nightly
pkg i xfce
termux-x11 :1 -xstartup "xfce4-session"
```

## Cost and gotchas
Android 8 or later. The APK comes from the repository's nightly releases. Android slows down off-screen applications, which the sharedUid variant fixes, reserved for Termux installed from GitHub. Some devices require `-legacy-drawing` or `-force-bgra`.

## What it is not
It is not a complete Linux desktop nor a virtual machine. Without a desktop environment installed, there is nothing to display.

## Alternatives
No alternative named in the README.

## For you
Skip it for data or AI work: only useful for tinkering with a graphical Linux on a phone, far from any training or production use.
