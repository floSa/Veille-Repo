# lzhgus/Capso

> **Native macOS screen capture and recording**, free software, alternative to CleanShot X.

## The problem
Good capture tools on macOS are paid. The built-in tool lacks annotation, OCR and history.

## What it actually does
Area, window and scrolling captures, annotation, beautification, MP4 or GIF recording with webcam, OCR, translation, history. Optional sharing to your own Cloudflare R2 bucket. Reusable building blocks as Swift packages.

## How it is wired
```mermaid
flowchart TD
  M["MenuBarController.swift"] --> C["CaptureCoordinator.swift"]
  C --> SM["ScreenCaptureManager.swift"]
  C --> Q["QuickAccessWindow.swift"]
  Q --> A["AnnotationEditorWindow.swift"]
  M --> O["OCRCoordinator.swift"]
  C --> H["HistoryStore.swift"]
```

## Trying it
```bash
brew tap lzhgus/tap
brew install --cask capso
```

## Cost and gotchas
macOS 15.0 minimum, screen, camera and microphone permissions. Building requires Xcode 16 and XcodeGen. R2 storage beyond the free tier is on you.

## What it is not
Not cross-platform. No capture hosting service; providers other than R2 are announced but not delivered.

## Alternatives
- CleanShot X: paid, compared in the README.
- Cap: paid, based on Tauri.
- Shottr: cheaper, without recording.

## For you
Worth watching if you are on a Mac: useful for documenting demos and dashboards, useless elsewhere.
