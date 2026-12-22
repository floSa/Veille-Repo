# ankidroid/Anki-Android

> **Android port of Anki**: spaced-repetition flashcards for learning and memorising on mobile.

## The problem
Without spaced repetition you quickly forget what you learn, and reviewing at the right moment by hand is impractical.

## What it actually does
Reviews cards with the FSRS algorithm, including text, images, sounds and MathJax.
Works mostly offline and syncs with AnkiWeb.
The `libanki` engine handles collections, scheduling and media beneath the interface.
An `api` module lets other apps add cards.

## How it is wired
```mermaid
flowchart TD
  DP["DeckPicker.kt"] --> REV["ReviewerFragment.kt"]
  DP --> NE["NoteEditor"]
  REV --> SCH["Scheduler.kt"]
  NE --> LA["LibAnki.kt"]
  LA --> COL["Collection.kt"]
  SY["Sync.kt"] --> LA
  API["AddContentApi.kt"] -.-> LA
```

## Trying it
No command documented: install through Google Play or F-Droid.

## Cost and gotchas
Free. Code under GPL-3.0, with part of the back end under AGPL-3.0 and the API under LGPL-3.0.
Sync goes through an AnkiWeb account.

## What it is not
Not the desktop version of Anki, and not a card generator.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it as a personal tool for memorising formulas and concepts, not as a technical building block for a project.
