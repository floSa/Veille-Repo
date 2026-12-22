# jqssun/android-titanium-browser

> **Android browser based on Chromium and Vanadium, with extension support.**

## The problem
Chrome on Android does not let you install extensions.

## What it actually does
It applies the Vanadium patches and additional patches to Chromium.
It installs extensions from the Chrome Web Store, Opera, Edge or from a local CRX.
It lets you set the WebRTC policy.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur Android"] --> UI["Interface"]
  UI --> ENG["Moteur Chromium"]
  UI --> MAN["Gestion des extensions"]
  MAN --> SAF["Sélecteur SAF"]
  MAN --> RUN["Exécution des extensions"]
  RUN --> ENG
```

## Trying it
```bash
gh attestation verify *.apk -R jqssun/android-titanium-browser
```

## Cost and gotchas
Free; building requires signing secrets and an Ubuntu machine or a runner.
Extensions add their own risk.

## What it is not
Not as hardened as GrapheneOS with Vanadium, the README says so. Not affiliated with the desktop Helium project.

## Alternatives
- Vanadium with GrapheneOS: stronger system-level protection.

## For you
Skip on the work side, it is a personal choice of mobile browser.
