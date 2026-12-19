# AienTech/dossier

> Self-hosted job search tool: one profile, tailored CV and cover letter, tracked applications.

## The problem
Tailoring a CV and letter to each offer, tracking applications and searching for jobs spreads the work across several tools.

## What it actually does
A single profile feeds the writing of a CV and a cover letter for each offer, with gaps flagged rather than invented. It aggregates job boards, tracks applications on a board, exports to PDF, and optionally connects to Gmail, Google Calendar and to Claude via MCP. The model is your choice: Ollama or LM Studio locally, or a hosted API.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  U["Navigateur"] --> APP["Dossier (un seul processus)"]
  APP --> DB[("PostgreSQL ou SQLite")]
  APP --> LLM["Modèle : Ollama, LM Studio ou API"]
  APP --> JOBS["Portails d'emploi"]
  APP --> PDF["Rendu PDF (Chromium)"]
```

## Trying it
```bash
mkdir ~/dossier && cd ~/dossier
curl -fsSL -o compose.yml https://raw.githubusercontent.com/AienTech/dossier/main/compose.production.yml
docker run --rm -it ghcr.io/aientech/dossier hash-password
docker compose up -d
```

## Cost and gotchas
About 2 GB of memory and an image of about 1.7 GB. A hosted model receives your profile and the offers. Job APIs (JSearch, Adzuna) may require their own keys.

## What it is not
Not multi-user: a single password, a single instance per database. English interface, desktop only.

## Alternatives
No alternative named in the README.

## For you
Ignore for a data, AI or MLOps watch: a personal job search tool unrelated to your field, even though it is clean and self-hostable.
