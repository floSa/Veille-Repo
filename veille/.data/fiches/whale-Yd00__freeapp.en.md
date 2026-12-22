# whale-Yd00/freeapp

> Phone-style **AI companion application**, local-first, for role play in Chinese.

## The problem
A plain chat window is ill-suited to a long relationship with a character.

## What it actually does
Messaging with characters, long-term memory, groups, social feed, forum, voice messages and stickers. Data stays in IndexedDB or the application's storage. No model is provided: you plug in an OpenAI-compatible API, a local model, and if needed ASR and TTS. Capacitor produces the Android APK.

## How it is wired
```mermaid
flowchart TD
  IDX["www/index.html"] --> SCR["www/script.js"]
  SCR --> PB["promptBuilder.js"]
  SCR --> MT["memoryTable.js"]
  SCR --> DM["dataMigrator.js"]
  SCR --> CAP["www/capacitor.js"]
  CAP --> NM["notificationManager.js"]
  CAP --> MA["MainActivity.java"]
```

## Trying it
```bash
git clone https://github.com/whale-Yd00/freeapp.git
cd freeapp
python -m http.server 8080
```

## Cost and gotchas
Model API at your expense. APK to be built with Node, Android Studio and JDK 17. Old versions contained an Umami statistics script, since removed.

## What it is not
Neither a hosted service nor an agent framework. The announced stage is beta and features may be unstable.

## Alternatives
None named in the README.

## For you
Skip unless you want to study a client-side character memory, as it is an entertainment product.
