# OnionUI/Onion

> **Enhanced system for Miyoo Mini consoles**, geared to retro emulation, for their owners.

## The problem
The stock system of these consoles offers few emulation and customisation features.

## What it actually does
Provides more than 100 emulators, auto-save and auto-resume and customisation options.
Bundled applications (settings, game switcher, package manager, clock) are built by the Makefile.
A website publishes the versioned documentation.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> CM["src/common"]
  CM --> TW["src/tweaks"]
  CM --> GS["src/gameSwitcher"]
  CM --> PM["src/packageManager"]
  TW --> GFX["include/gfx"]
  PM --> CJ["include/cjson"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, GPL-3.0. Requires a Miyoo Mini or Mini+ console.

## What it is not
Not a system for PCs or smartphones.
The README describes neither installation nor games.

## Alternatives
No alternative named in the README.

## For you
Skip: firmware for a leisure console, unrelated to your job.
