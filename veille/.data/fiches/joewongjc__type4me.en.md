# joewongjc/type4me

> **Voice dictation** for macOS with LLM processing, history and customizable modes.

## The problem
AI dictation tools are expensive, closed or not very configurable.

## What it actually does
A shortcut records, transcribes (15 cloud providers, or SenseVoice and Qwen3-ASR locally) then inserts the text.
Eight modes: raw, contextual, translation, questions, Mac actions, polishing, prompt, delegation.
Vocabulary, cost history and local backups; URL scheme for automation.

## How it is wired
```mermaid
flowchart TD
  H["HotkeyManager"] --> A["AudioCaptureEngine"]
  A --> S["RecognitionSession"]
  S --> ASR["ASRProvider"]
  S --> L["LLMClient"]
  S --> I["TextInjectionEngine"]
  S --> DB["HistoryStore"]
```

## Trying it
```bash
open 'type4me://settings'
open -g 'type4me://toggle'
```
Installation via DMG from the downloads.

## Cost and gotchas
Voice and LLM keys at your expense; local mode requires Apple Silicon and about 8 GB. The app is not certified by Apple and the README suggests disabling Gatekeeper (`spctl --master-disable`): to be avoided.

## What it is not
Not an agent able to drive everything on the Mac. The 100% accuracy promised by the author is not demonstrated. macOS 14 minimum.

## Alternatives
No alternative repository named in the README.

## For you
Interesting if you dictate prompts on Mac; read the security instructions and prefer compiling or removing only the quarantine.
