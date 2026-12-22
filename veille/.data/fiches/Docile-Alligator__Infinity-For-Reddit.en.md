# Docile-Alligator/Infinity-For-Reddit

> Ad-free **Reddit client for Android** in Java, for mobile users.

## The problem
Some users want to read Reddit without ads, with smoother navigation than the original app.

## What it actually does
Browsing, comments, votes, posting and editing messages, notifications, auto-scroll. Distributed on Google Play and GitHub, with a Patreon version without Google services; an iOS version exists.

## How it is wired
Diagram simplified from the original.
```mermaid
flowchart TD
  root["build.gradle"] --> appg["app/build.gradle"]
  appg --> src["app/src"]
  pro["proguard-rules.pro"] --> src
  aar["customtextview-2.1.aar"] --> src
  src --> meta["fastlane/metadata"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
A Reddit account is needed to interact; the repository offers donations and a Patreon version.

## What it is not
Not an official Reddit app, and not a data collection tool.

## Alternatives
None named in the README.

## For you
Skip it: a reading app, of no value for collecting or analysing data.
