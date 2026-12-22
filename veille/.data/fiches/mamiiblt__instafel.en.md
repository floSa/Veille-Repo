# mamiiblt/instafel

> **A set of tools that modifies the Instagram APK to add features.**

## The problem
The official application does not offer the settings some advanced users want.
Patching each new version by hand is tedious.

## What it actually does
Fetches the Instagram alpha APK from Google Play (GPlayAPI).
The patcher injects the Instafel features into it from the patcher-core definitions.
An updater handles OTA updates.
A site documents guides and libraries.

## How it is wired
```mermaid
flowchart TD
  GP["gplayapi"] --> PT["patcher"]
  PC["patcher-core"] --> PT
  CFG[".config/ifl_config.json"] --> PT
  PT --> APP["app"]
  UPD["updater"] --> APP
  WEB["website"] --> UPD
```

## Trying it
No documented command. Binaries are taken from the releases.

## Cost and gotchas
Free; commercial use or personal gain is forbidden by the README.
Modifying Instagram can put your account at risk: the project is not affiliated with Meta.

## What it is not
It is not an official application nor an alternative client written from scratch.
It is stated to be for educational purposes only.

## Alternatives
None named in the README.

## For you
Skip it: tampering with a third-party APK carries an account risk and brings nothing to data or MLOps work.
