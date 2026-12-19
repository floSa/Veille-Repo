# cynicalight/NeoRead

> Local EPUB and PDF reader for books and scientific papers, with bilingual translation and an AI assistant that cites its sources.

## The problem
Reading tools often boil down to "upload a file, get a summary": layout, annotations and precise referencing get lost along the way.

## What it actually does
Manages a library of books and documents, with annotations, Markdown notes and export. PDFs are analyzed locally (OCR, formulas in LaTeX, references). Original, parallel, reflow and translation views. An AI assistant answers with clickable references back to the text and can search the whole library. Work mode with a local folder, skills and MCP.

## How it is wired
```mermaid
flowchart LR
  A[apps/desktop Electron] --> B[apps/web React]
  A --> C[apps/server Go + CLI neoread]
  C --> D[(SQLite + fichiers originaux)]
  C --> E[apps/processor PDF / OCR]
  C --> F[apps/agent]
  F --> G[Modèle de l'utilisateur]
```

## Trying it
```bash
git clone https://github.com/cynicalight/NeoRead.git
cd NeoRead
pnpm install
pnpm desktop
```

## Cost and gotchas
Node 22+, pnpm 10.30.3 and Go 1.26.5+ to build. First build: download of about 67 MB of layout model. Translation and the assistant require your own account or API key, at your expense. No license declared: reuse of the code is uncertain.

## What it is not
Not an automatic summarization tool. Handles neither password-protected PDFs, nor DRM-protected EPUBs, nor vertical layout. The installers are presented as a mirror of "NeoRead Pro".

## Alternatives
- Zotero: compared for PDF rendering speed in the README.

## For you
Watch: reading papers with a sourced assistant and local data, useful for a data profile; the lack of a license and the single maintainer remain obstacles.
