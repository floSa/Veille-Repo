# ruzin/stenoai

> **Meeting notepad** that records, transcribes and summarizes locally, for professionals.

## The problem
Meeting-note tools send audio to the cloud, which rules them out for confidential topics.

## What it actually does
Captures microphone and system audio, transcribes with Parakeet or Whisper, summarizes via Ollama.
Separates speakers on macOS, answers questions about the notes, exports to Markdown.
Optional cloud providers and a `steno` skill for agents.

## How it is wired
```mermaid
flowchart TD
  REND["app/renderer/"] --> REC["simple_recorder.py"]
  REC --> SRC["src/ transcription"]
  SRC --> DIA["diarize-sidecar"]
  REND --> AUD["native-audio-helper"]
  MCP["app/steno-mcp/"] --> SK["skills/steno/"]
```

## Trying it
```bash
git clone https://github.com/stenolabs/stenoai.git
cd stenoai
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd app
npm install
npm start
```

## Cost and gotchas
Models of several GB to download; the build targets Apple Silicon.
Windows and Linux are in alpha, unsigned, with CPU summarization on Windows. Get participants' consent.

## What it is not
It is not fully local if you enable a cloud model or cloud transcription.
Acoustic speaker separation remains macOS-only.

## Alternatives
None cited as a replacement; the `granola-to-steno` skill is for migrating from Granola.

## For you
Worth trying on a Mac, since the local transcription-then-LLM pipeline is useful and readable for an AI profile.
