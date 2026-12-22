# Aliothmoon/MAA-Meow

> An Android **port** of MAA, which automates the daily tasks of the game Arknights.

## The problem
MAA required a PC or an emulator to automate the game.

## What it actually does
Runs MAA Core on the phone, recognises the screen and acts, in a floating window or on a background virtual screen, with scheduled tasks and automatic updates.

## How it is wired
```mermaid
flowchart TD
  SC["setup_maa_core.py"] --> APP["app/src"]
  BL["build-logic"] --> APP
  ANN["annotation-api"] --> KSP["ksp-processor"]
  KSP --> APP
  HID["hidden-api"] --> APP
  APP --> SH["Shizuku ou root"]
```

## Trying it
No usage command documented: download the latest version, Android 9 or later.

## Cost and gotchas
Shizuku or root required. Unstable features, anonymous telemetry that can be disabled, and automating a game may breach its terms.

## What it is not
Not an official product of the game, nor a general-purpose automation tool.

## Alternatives
MaaAssistantArknights: the original project, on PC.

## For you
Skip it: a game bot, interesting at most as an example of applied image recognition.
