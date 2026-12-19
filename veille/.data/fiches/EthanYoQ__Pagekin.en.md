# EthanYoQ/Pagekin

> Free desktop software for writing long novels with an AI that proposes and lets the author decide.

## The problem
Novel generators overwrite the author's text and lose the thread: characters, clues and plotlines contradict each other as chapters go by.

## What it actually does
Per-chapter outline, per-chapter state of characters and relationships, narrative threads with deadlines, context rebuilt for each chapter instead of an ever-growing conversation, and a knowledge base with search. Revisions are compared paragraph by paragraph and the author chooses. Data stays local (folder plus SQLite). Models: OpenAI-compatible, Responses, Gemini, Anthropic, or Ollama locally. Interface in Chinese, English and Japanese.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[Application de bureau] --> B[Dossier d'œuvre et SQLite]
  A --> C[Blueprint chapitres]
  A --> D[État personnages et fils]
  A --> E[Recherche et reclassement]
  A --> F[Modèle choisi ou Ollama]
```

## Trying it
```bash
winget install --id EthanYoQ.Pagekin --exact --source winget
```
For macOS or Linux, download the installer from the Releases.

## Cost and gotchas
Free; model calls are billed by the provider, free with Ollama. The text and relevant settings are sent to the configured model. Installers are unsigned (Windows, ad hoc Mac, deb). An optional improvement program sends anonymous usage statistics every week.

## What it is not
Not a one-click generator. Not offline unless the model, vector search and reranking are all local.

## Alternatives
No alternative cited in the README.

## For you
Ignore: a fiction-writing tool unrelated to data / AI / MLOps; only its per-chapter state management is worth borrowing for long-context agents.
