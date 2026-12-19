# Priyanshu-byte-coder/devtrack

> Web application that turns GitHub activity into a playful score, rank and worldwide leaderboard.

## The problem
Your GitHub activity is hard to summarize or show off. DevTrack turns it into a shareable player card.

## What it actually does
After a GitHub login, it computes a score from 0 to 1000, a tier from Bronze to Legend, XP and a global rank from commits, PRs and reviews. Provides README badges, duels between friends and yearly recaps. An AI (Claude and Groq) generates a CV and a "code personality".

## How it is wired
```mermaid
flowchart LR
    A["Navigateur"] --> B["Next.js 16"]
    B --> C["NextAuth : OAuth GitHub"]
    B --> D["Supabase PostgreSQL"]
    B --> E["API GitHub"]
    B --> F["Claude et Groq"]
    G["GitHub Actions : tâches planifiées"] --> D
```
Simplified diagram based on the card, no diagram provided.

## Trying it
```bash
git clone https://github.com/Priyanshu-byte-coder/devtrack.git
cd devtrack
pnpm install
pnpm dev:demo
```

## Cost and gotchas
Demo mode runs with no account or key. A real deployment requires a Supabase project, a GitHub OAuth app and probably Anthropic and Groq keys. 147 open issues.

## What it is not
Not a productivity or reliable measurement tool: it is a ranking game. The score depends on formulas specific to the service.

## Alternatives
No alternative named in the README.

## For you
Ignore: it is GitHub profile gamification, with no value for data, AI or MLOps work.
