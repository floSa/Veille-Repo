# wasi-master/wmkeyboard

> **Offline multilingual Android keyboard**, with glide typing and an 89-tool toolbox.

## The problem
A keyboard sees everything you type, and the most widespread ones send data to servers. The free alternatives lack features.

## What it actually does
Written in Kotlin and Jetpack Compose, with text engines in Rust. Local prediction and correction, transliteration (Bengali Avro, pinyin), OCR, Whisper or Parakeet dictation, embedded LiteRT-LM or GGUF LLM, sandboxed Lua plugins.

## How it is wired
```mermaid
flowchart TD
  APP["app"] --> IME["feature/ime"]
  APP --> FT["feature/tools"]
  IME --> LANG["core/language"]
  IME --> SET["core/settings"]
  FT --> CONT["core/content"]
  LANG --> ENG["native/wm-engine"]
  TOOLS["tools/ hors ligne"] --> LANG
```

## Trying it
```bash
./gradlew assembleIntlDebug
./gradlew unitTests
```

## Cost and gotchas
Free; remote AI services use your own key. The standard version bundles ML Kit, which sends its diagnostics to Google; take F-Droid or the offline version to avoid it. Android 7 minimum.

## What it is not
It is not entirely network-free: weather, online translation, GIFs and search access it when you use them. Project from August 2026, written by one person with AI assistance.

## Alternatives
None named; the README only mentions FlorisBoard, HeliBoard and FUTO for importing layouts.

## For you
Worth watching: a fine example of embedded models (ASR, LLM, OCR) on mobile, useful to study, but very young and carried by a single author.
