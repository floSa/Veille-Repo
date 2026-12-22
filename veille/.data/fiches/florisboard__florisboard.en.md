# florisboard/florisboard

> **Free, privacy-respecting Android keyboard, still in beta.**

## The problem
Proprietary keyboards see everything you type.
Free alternatives are often not very customisable.

## What it actually does
Keyboard for Android 8 and above, with a clipboard manager, themes, emojis and extensions.
A community store distributes themes.
Processing stays on the device according to the architecture description.

## How it is wired
```mermaid
flowchart TD
  OS["Android OS"] --> SVC["FlorisImeService.kt"]
  SVC --> IN["InputEventDispatcher.kt"]
  IN --> KM["KeyboardManager.kt"]
  IN --> NLP["NlpManager.kt"]
  KM --> LM["LayoutManager.kt"]
  SVC --> CLIP["ClipboardFileStorage.kt"]
```

## Trying it
```bash
apksigner verify --print-certs florisboard--.apk
```

## Cost and gotchas
Free; installation through Google Play (test group), Obtainium or APK.
Check the signature fingerprint of a manual APK.

## What it is not
No word suggestions or spell checker in current versions.
No iOS version.

## Alternatives
None cited in the README.

## For you
Watch it for privacy on your phone; the lack of suggestions makes it uncomfortable day to day.
