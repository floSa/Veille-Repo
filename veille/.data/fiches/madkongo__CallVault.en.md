# madkongo/CallVault

> **Android app that records, transcribes and summarises calls on the phone.**

## The problem
Android blocks call recording, and transcription services send the audio elsewhere.

## What it actually does
Records regular and app calls with shell privilege, through embedded ADB or Shizuku.
Transcribes with whisper.cpp and summarises with llama.cpp and Gemma, on the CPU.
Attributes speakers from the two channels; exports to text, SRT or JSON.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> BG["app/build.gradle.kts"]
  GR["libs.versions.toml"] --> BG
  BG --> SRC["app/src"]
  SRC --> SCH["app/schemas"]
  TL["tools/release"] --> BG
  DC["tools/device-checks"] --> SRC
```

## Trying it
```bash
git clone --recursive https://github.com/madkongo/CallVault.git
cd CallVault
./gradlew assembleRelease
```

## Cost and gotchas
Android 11 and ARM64; models from 190 MB to 2.6 GB, and JDK 17 with NDK to compile.
Recording a call is regulated; Wi-Fi is required once after each reboot.

## What it is not
Not available on Google Play, and app capture has only been verified on two phones.
Relies on hidden Android APIs that may break.

## Alternatives
- kitsumed/ShizuCallRecorder: the original project, if you already use Shizuku.

## For you
Keep an eye on it: a good concrete example of on-device transcription and summarisation, worth watching for local inference.
