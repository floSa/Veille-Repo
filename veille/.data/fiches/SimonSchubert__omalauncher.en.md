# SimonSchubert/omalauncher

> Android home screen in the Omarchy style, with an optional Arch Linux ARM under proot and coding agents.

## The problem
An Android phone does not easily give access to a desktop Linux environment integrated into the interface, nor to coding agents from the home screen.

## What it actually does
Android launcher with 23 Omarchy themes and widgets written in OWL. An Arch Linux ARM runs without root under proot; the launcher serves as a Wayland compositor, and each Linux window becomes an Android task. The bottom bar sends a prompt to Claude Code, Codex, Copilot or opencode. The `omalauncher` command exposes location, calendar, battery, files.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  A[app/ Kotlin Compose] --> B[Compositeur Wayland JNI]
  B --> C[proot Arch Linux ARM]
  A --> D[owl/ widgets]
  C --> E[Agents de code en terminal]
  C --> F[commande omalauncher]
  F --> A
```

## Trying it
```bash
./scripts/fetch-proot.sh
JAVA_HOME=<JDK 17> ./scripts/fetch-sherpa.sh
./gradlew :app:installFossDebug
```

## Cost and gotchas
An arm64 phone running Android 10 or later. The Linux system weighs about 830 MB to download. Built with JDK 17 and Gradle. A license is present but not identified by GitHub: check it before reuse. 277 open issues.

## What it is not
Not a lightweight standalone launcher: the coding agents and the Linux system demand resources. `omalauncher screen` requires accessibility, which is absent from the Google Play version.

## Alternatives
No alternative named in the README.

## For you
Ignore: a mobile curiosity, unrelated to data or MLOps work, and with an uncertain license.
