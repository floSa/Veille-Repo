# advplyr/audiobookshelf-app

> **Mobile app for listening to audiobooks from a self-hosted Audiobookshelf server.**

## The problem
A personal audiobook server needs a mobile client.
Progress has to stay synchronised.

## What it actually does
A shared Nuxt and Vue interface, wrapped with Capacitor.
Native plugins handle playback on Android and iOS.
Progress is synchronised with the server.

## How it is wired
```mermaid
flowchart TD
  ui["AudioPlayer.vue"] --> pc["AbsAudioPlayer.js"]
  pc --> kt["AbsAudioPlayer.kt"]
  pc --> sw["AbsAudioPlayer.swift"]
  kt --> svc["PlayerNotificationService.kt"]
  sw --> pl["AudioPlayer.swift"]
  pl --> api["ApiClient.swift"]
```

## Trying it
```bash
npm install
npm run generate
npx cap sync
npx cap open android
```

## Cost and gotchas
An Audiobookshelf server is mandatory; Android is in beta.
The iOS beta is full; 573 open issues.

## What it is not
It is not the server.
According to the documentation, it is not a standalone file player.

## Alternatives
No alternative named in the README.

## For you
Skip: self-hosted leisure, nothing for a data / AI profile.
