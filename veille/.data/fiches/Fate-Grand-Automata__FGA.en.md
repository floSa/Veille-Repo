# Fate-Grand-Automata/FGA

> **Android application** automating the repetitive battles of the game FGO, for players.

## The problem
Farming resources means repeating the same battles by hand.

## What it actually does
Captures the screen (Media Projection), recognises elements with OpenCV and simulates taps through accessibility.
A floating button launches the script suited to the current screen.
The application does not modify the game.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> SC["scripts/src"]
  APP --> PR["prefs/src"]
  SC --> LA["libautomata/src"]
  PR --> LA
  FL["fastlane/Fastfile"] --> APP
  WK["wiki"] --> APP
```

## Trying it
No documented command: download from the site, start the service, grant the permissions, open FGO and press play.

## Cost and gotchas
Free, MIT, Android 7 or later. Automation may break the game's rules and put the account at risk (not mentioned in the README).

## What it is not
Not a tool to play the story for you.
Not generic: limited to FGO.

## Alternatives
- FGO-Lua: the original that this one is a port of, with a time limit.

## For you
Skip as a tool; the vision-plus-clicks architecture is only an example of classic visual automation.
