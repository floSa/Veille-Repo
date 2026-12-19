# soumatheusgomes/vibe-coding-toolkit

> Library of prompts and templates to set up a machine and projects with coding agents.

## The problem
Setting up agents, rules, documentation and quality checks on a project is repetitive and inconsistent from one project to the next.

## What it actually does
Prompts to paste into an agent (Claude Code, Codex): prepare the machine, start a Next.js project, adopt an existing project. They install AGENTS.md, Vercel skills, Context7, ESLint and guardrails, then verify. The code stays in your project.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  A["docs/prompts/10 : machine"] --> D["Agent (Claude Code / Codex)"]
  B["docs/prompts/11 : nouveau projet"] --> D
  C["docs/prompts/12 : projet existant"] --> D
  D --> E["templates/"]
  D --> F["Vérifications"]
```

## Trying it
```bash
node --test scripts/validate-docs.test.mjs
node scripts/validate-docs.mjs
node scripts/validate-next.mjs
```
The real usage: paste into the agent "Read https://raw.githubusercontent.com/soumatheusgomes/vibe-coding-toolkit/main/docs/prompts/11-next-project-bootstrap.md and execute setup in this directory."

## Cost and gotchas
Free, but the agent consumes your tokens and modifies your machine or repository. Full validation requires Node 24 and network access. Project bootstrapping targets Next.js, Drizzle and PostgreSQL.

## What it is not
Not an application generator or a framework. It proves nothing without an agent that has terminal access.

## Alternatives
No alternative named in the README (it relies on Superpowers, Ponytail, Caveman, RTK).

## For you
Ignore: these are mostly prompts centered on a Next.js stack, of little use for data/MLOps work.
