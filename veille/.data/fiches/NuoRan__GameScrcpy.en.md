# NuoRan/GameScrcpy

> **Windows application** for playing Android games with keyboard, mouse and gamepad.

## The problem
Playing a mobile game on a large screen without key mapping is hardly practical.

## What it actually does
Mirrors the phone screen and converts inputs into touch gestures. Blueprints or TypeScript, with image recognition, automate actions. AI assistance using your own API and a local MCP server are offered.

## How it is wired
```mermaid
flowchart TD
  UI["src/ui"] --> APP["src/app"]
  BP["src/bp"] --> APP
  SC["src/script"] --> APP
  APP --> SRV["android/server"]
  SRV --> PR["android/protocol"]
  APP --> TP["third_party"]
```

## Trying it
Download the installer or the portable archive. From source:
```bash
$env:GS_QT_DIR = 'C:\Qt\6.12.1\msvc2022_64'
. .\tools\dev-env.ps1
cmake --workflow --preset msvc-debug
```

## Cost and gotchas
Windows 10 or 11 and Android 9 or later, with USB debugging enabled. Unsigned binary. Automation may break a game's rules.

## What it is not
Not an emulator: the game runs on the phone. The AI assistant is not free, your API is billed.

## Alternatives
scrcpy, the design reference, and QtScrcpy, the basis of version 1.

## For you
Skip: a gaming tool, even though the MCP integration is an interesting example.
