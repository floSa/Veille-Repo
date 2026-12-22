# fishjar/kiss-translator

> **Extension and userscript for bilingual translation of web pages and subtitles.**

## The problem
Reading pages or videos in a foreign language forces you to copy and paste into a translator.

## What it actually does
Shows original and translation side by side, translates input fields, selections and YouTube subtitles. Engine of your choice: Google, Microsoft, DeepL, LLMs including Ollama, or Chrome's built-in AI. Per-site rules and self-hostable synchronisation.

## How it is wired
```mermaid
flowchart TD
  V["src/views"] --> BG["src/background.js"]
  BG --> PR["src/providers"]
  SUB["src/subtitle"] --> L["src/libs"]
  PR --> L
  LA["src/localAi"] --> L
```

## Trying it
```bash
git clone https://github.com/fishjar/kiss-translator.git
cd kiss-translator
pnpm install
pnpm build
```

## Cost and gotchas
The extension is free; paid APIs are at your expense. With Ollama, use the OpenAI-compatible address and `OLLAMA_ORIGINS=*`.

## What it is not
Not a translator in itself: it sends the text to the chosen service. The userscript version is more limited.

## Alternatives
None named in the README.

## For you
Handy with a local Ollama model for reading foreign documentation without sending the text to a third party.
