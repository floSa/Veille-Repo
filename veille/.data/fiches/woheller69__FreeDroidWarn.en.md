# woheller69/FreeDroidWarn

> An Android library displaying a warning against the developer verification imposed by Google.

## The problem
Google has announced it will require developer identity on certified devices. Users of free software apps do not necessarily know this.

## What it actually does
A single class shows a dialog box on update, with text translated into many languages. No network calls. The README also details installing APKs via ADB.

## How it is wired
```mermaid
flowchart TD
  H["Application hôte"] --> F["FreeDroidWarn.java"]
  F --> AN["Android framework"]
  F --> S["values/strings.xml"]
  G["library/build.gradle"] --> F
  R["README.md"] --> H
```

## Trying it
No shell command; Gradle dependency via JitPack:
```gradle
implementation 'com.github.woheller69:FreeDroidWarn:V1.+'
```

## Cost and gotchas
Free. The `V1.+` version is not pinned: a reproducible project must pin it.

## What it is not
It is not a workaround for the verification. The displayed text takes a stance and announces that the app will stop working.

## Alternatives
None named in the README.

## For you
Skip: an activist message for Android developers, outside your field.
