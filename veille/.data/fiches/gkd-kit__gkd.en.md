# gkd-kit/gkd

> **Android application** that automatically taps the screen according to custom selector rules.

## The problem
Some applications impose splash screens or repetitive confirmations. Doing them by hand is tiresome, and a coordinate-based auto-clicker breaks quickly.

## What it actually does
It locates interface nodes with a CSS-like selector, then clicks or acts when the conditions are met.
Rules are local or come from remote subscriptions; none are provided by default.
A screenshot review helps write the rules.

## How it is wired
```mermaid
flowchart TD
  SEL["gkd-selector"] --> APP["gkd-app"]
  DB["gkd-db"] --> APP
  HID["gkd-hidden-api"] --> AND["gkd-android"]
  AIDL["gkd-aidl"] --> AND
  APP --> AND
  FIX["gkd-a11y-fixture"] --> AND
```

## Trying it
No documented command in the README: the application is installed from the project's releases.

## Cost and gotchas
Free. You must add rules or a third-party subscription yourself, whose content should be checked before entrusting it with your screen.

## What it is not
Not a catalogue of ready-made rules. The project states it is for learning only and forbids commercial or illegal use. The README is in Chinese.

## Alternatives
None named in the README.

## For you
Skip: it is a personal Android utility, unrelated to data or MLOps.
