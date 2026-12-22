# NyaomiDEV/Ampersand

> **Tracking and journaling app** for people with complex dissociative disorders (DID, OSDD).

## The problem
Tracking states and recording one's dissociative experience requires a suitable and private tool.

## What it actually does
Tracking and journal, on mobile and desktop.
Vue interface in a Tauri shell, with a native Android and iOS plugin and application lock.
JSON translations per language.

## How it is wired
```mermaid
flowchart TD
APP["src/App.vue"] --> V["src/views"]
V --> L["src/lib"]
L --> RS["src-tauri commands.rs"]
RS --> PL["src-tauri-plugin"]
PL --> AN["android"]
PL --> IOS["ios"]
TR["translations"] --> APP
```

## Trying it
No commands: install via Obtainium, AltStore or SideStore, GitHub releases or Google Play.

## Cost and gotchas
Free, donations through Liberapay.
AGPL-3.0 in case of reuse.

## What it is not
Not a medical device nor medical advice.
The authors also describe it as a research project.

## Alternatives
None named in the README.

## For you
Skip for your work, since it is a specialised personal-use application.
