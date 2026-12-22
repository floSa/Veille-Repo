# tristinbaker/IdleFantasy

> **Offline idle RPG for Android, with no account and no ads.**

## The problem
Mobile idle games often push purchases, energy systems and a permanent connection.
This game removes those constraints.

## What it actually does
The hero trains for up to an hour with the app closed, then you collect experience and loot.
23 skills, 37 dungeons, quests, guilds, housing and pets.
Written in Kotlin with Jetpack Compose and Room, translated into 23 languages.

## How it is wired
```mermaid
flowchart TD
  GRD["build.gradle.kts"] --> SRC["app/src"]
  SCH["app/schemas"] --> SRC
  SRC --> WS["wiki/src"]
  WS --> GEN["docs/gen"]
  REL["release.sh"] --> FD["docs/fdroid"]
  SRC --> SYN["sync-server/server.py"]
```

## Trying it
```bash
git clone https://github.com/tristinbaker/IdleFantasy.git
cd IdleFantasy
./gradlew :app:assembleDebug
```

## Cost and gotchas
Free; install through the F-Droid repository or the APK from the releases.
Building requires Android Studio, JDK 17 and the Android 35 SDK.

## What it is not
Not an online game.
Not a reusable library of game mechanics.

## Alternatives
None named in the README.

## For you
Skip: it is a hobby, with no technical interest for data or AI.
