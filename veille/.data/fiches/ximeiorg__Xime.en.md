# ximeiorg/Xime

> An **Android keyboard** for typing Chinese in wubi or pinyin, built on the Rime engine.

## The problem
Common Chinese keyboards handle wubi poorly or force the cloud on you.

## What it actually does
It offers wubi 86/98, pinyin and custom schemas, with full keyboard, T9, handwriting and floating keyboard.
Dictation works offline (zipformer2), and a transformer model predicts text.
Lua plugins add emojis, online speech recognition and clipboard sync.

## How it is wired
```mermaid
flowchart TD
  app["app/src"] --> plug["plugin-core/src"]
  app --> lex["lexicon-core/src"]
  plug --> asr["plugins/funasr-asr"]
  plug --> clip["plugins/s3-clipboard-sync"]
  sdk["docs/sdk manifest.schema.json"] --> plug
```

## Trying it
```bash
git clone --recursive https://github.com/ximeiorg/Xime.git
./gradlew assembleRelease
```

## Cost and gotchas
Android 9 minimum. Online plugins (FunAsr, Volc) and sync send data to third-party services.
A keyboard sees everything you type: check the enabled plugins.

## What it is not
It is not a general-purpose multilingual keyboard: it targets Chinese input, with priority on wubi.
The Windows and Linux versions are separate projects.

## Alternatives
- Trime: cited as a Rime configuration reference.
- fcitx5-android: cited as a keyboard layout reference.

## For you
Skip unless you type Chinese; only the use of onnxruntime on mobile for dictation and prediction could be inspiring.
