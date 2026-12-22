# Cyletix/CyIME

> **Open-source Android keyboard based on Rime, with offline voice, handwriting and OCR.**

## The problem
Common Chinese keyboards send your input online and cover multimodal input poorly.

## What it actually does
Chinese input (pinyin, double pinyin, Wubi) and ten other languages.
SenseVoice speech recognition, handwriting, LaTeX and OCR on the phone.
Real-time subtitles with speaker separation.
Sentence models trained by the author and Lua plugins.

## How it is wired
```mermaid
flowchart TD
  DATA["app/data/"] --> SRC["app/src/"]
  CORE["plugin-core/"] --> SRC
  PLG["plugins/"] --> CORE
  STORE["store/"] --> SRC
  PAT["patches/"] --> BL["app/build-logic/"]
  BL --> SRC
```

## Trying it
```bash
git clone --recursive https://github.com/Cyletix/CyIME.git
./gradlew assembleDebug
```

## Cost and gotchas
Android 9 minimum, ARM64; building requires JDK 17 and the NDK.
The handwritten formula model is trained on non-commercial data; check the APK signature, forks are circulating.

## What it is not
Not a keyboard for French alone, and with no official Linux version. The Windows version is not public.

## Alternatives
- Xime: the GPL-3.0 base that CyIME is a fork of.

## For you
Worth watching as an example of on-device inference (ONNX, sherpa-onnx) on mobile, not as a daily tool.
