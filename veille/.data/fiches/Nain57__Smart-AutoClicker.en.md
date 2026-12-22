# Nain57/Smart-AutoClicker

> **Android auto-clicker triggered by image detection**, to automate repetitive gestures on a phone.

## The problem
Repeating the same taps in an app without an API takes time; a fixed-position click does not follow the screen.

## What it actually does
Clicks and swipes triggered by a detected image, timers, counters or Android broadcasts.
A simple mode works as a classic auto-clicker; interactive tutorials teach it.

## How it is wired
```mermaid
flowchart TD
  APP["smartautoclicker"] --> FSC["feature/smart-config"]
  APP --> FDC["feature/dumb-config"]
  FSC --> CSM["core/smart"]
  FDC --> CDU["core/dumb"]
  CSM --> CCO["core/common"]
  CDU --> CCO
  OCR["scripts/ocr-models"] --> CSM
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, GPL-3.0. Some apps may block the tool; the author offers an obfuscated version. Automation may violate a service's terms.

## What it is not
Not an app testing framework nor an AI agent. Detection relies on reference images that you configure.

## Alternatives
None named in the README.

## For you
Skip it for your job: useful for personal use, but according to the README not drivable as a test or pipeline building block.
