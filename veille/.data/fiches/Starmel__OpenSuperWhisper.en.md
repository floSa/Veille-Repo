# Starmel/OpenSuperWhisper

> macOS app for local dictation and transcription with Whisper, for those who would rather speak than type.

## The problem
Dictating text into any application often goes through a cloud service or a barely configurable tool.

## What it actually does
A keyboard shortcut, a modifier key or a mouse button starts recording. The audio goes to a transcription service that picks a Whisper or Parakeet engine, then the text is pasted via the clipboard. You can also drag and drop audio files, choose your microphone and download models from within the app.

## How it is wired
```mermaid
flowchart TD
  SH["ShortcutManager.swift"] --> RSC["RecordingSessionController.swift"]
  RSC --> AR["AudioRecorder.swift"]
  RSC --> IND["IndicatorWindowManager.swift"]
  AR --> TS["TranscriptionService.swift"]
  TS --> WE["Engines/WhisperEngine.swift"]
  TS --> FA["Engines/FluidAudioEngine.swift"]
  TS --> CB["Utils/ClipboardUtil.swift"]
```

## Trying it
```bash
brew update
brew install opensuperwhisper
```

## Cost and gotchas
Free, models to download. macOS on Apple Silicon only (Intel planned). Building locally requires cmake, libomp, rust and ruby, plus `./run.sh build`.

## What it is not
Not cross-platform nor a streaming transcription service: streaming is still on the to-do list. A single maintainer.

## Alternatives
No alternative named in the README.

## For you
Worth watching: handy if you are on macOS Apple Silicon and want local dictation; of no interest for a server pipeline.
