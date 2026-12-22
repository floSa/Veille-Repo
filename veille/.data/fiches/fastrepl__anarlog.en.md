# fastrepl/anarlog

> **Local meeting notepad** with transcription and AI summaries, with no bot in the call.

## The problem
AI note takers send a bot into the meeting and the conversations to their cloud.
Hard to get through a security review.

## What it actually does
Captures the device's audio and transcribes on the spot or through a chosen provider.
Keeps sessions, notes and transcripts in SQLite, recordings as files.
Summaries and chat through a local model (Ollama, LM Studio), your own key or a hosted plan.
Also provides a CLI with an MCP server, and exports to Markdown.

## How it is wired
```mermaid
flowchart TD
  AD["apps/desktop"] --> CR["crates : audio, transcription, stockage"]
  AM["apps/mobile"] --> PK["packages : editor, ui, api-client"]
  AA["apps/api"] --> CR
  PK --> AA
  AA --> SB["supabase"]
  AP["skills/anarlog"] --> AA
```

## Trying it
```bash
bash scripts/setup-linux.sh
pnpm install --frozen-lockfile
pnpm dev:desktop
```

## Cost and gotchas
Free locally; hosted AI, CloudSync and enterprise components under a commercial licence.
Building requires Node 22, pnpm, Rust 1.94.0 and the Tauri dependencies.

## What it is not
Not fully local by default: it depends on the providers chosen in the settings.
The team now mainly develops char, another product. The enterprise/ folder is not MIT.

## Alternatives
No alternative repository named in the README.

## For you
Watch it: a good concrete case of local transcription plus a swappable LLM, but the team's attention has moved to char.
