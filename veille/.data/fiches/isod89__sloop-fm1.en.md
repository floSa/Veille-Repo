# isod89/sloop-fm1

> **Free firmware** turning the M-VAVE FM-1 synthesizer into a four-track groovebox, for musicians.

## The problem
The stock firmware limits the FM-1 to use as a synthesizer.
This replacement adds a drum machine, a sequencer and live-played effects.

## What it actually does
Three synths and a 16-sound drum kit, twelve synthesis engines, 153 sounds, 37 kits.
Sequencer with parameter locks, 27 live effects, USB audio, MIDI and clock.
A web editor manages patterns, samples, backups and installation.

## How it is wired
```mermaid
flowchart TD
  MAIN["firmware/src/main.c"] --> SEQ["firmware/src/seq.c"]
  MAIN --> UI["firmware/src/ui.c"]
  SEQ --> ENG["firmware/src/engines.c"]
  ENG --> FX["firmware/src/audio.c fx.c"]
  FX --> HAL["firmware/hal/"]
  WEB["web/fm1ota.js"] --> LOAD["firmware/loader/"]
```

## Trying it
No command in the portion of the README provided: installation goes through the browser and the web editor.

## Cost and gotchas
Free, but you must own an FM-1. Beta status, install at your own risk; make a backup, returning to the official firmware goes through M-UPGRADE.

## What it is not
Not computer software nor an official M-VAVE product.
Based on Felucca by Leo Kuroshita, it has no factory patterns: everything is yours to play.

## Alternatives
- Felucca: the base SLOOP derives from.

## For you
Skip for a data or AI profile: it is audio firmware for a specific device, unrelated to this line of work.
