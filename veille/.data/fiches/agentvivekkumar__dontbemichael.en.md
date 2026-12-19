# agentvivekkumar/dontbemichael

> Desktop application that runs a team of Claude Code agents, led by "Michael", for a small business.

## The problem
A small business owner juggles finance, support, sales and marketing with no way to delegate to AI assistants that keep their context.

## What it actually does
Each member is a Claude Code process in its own terminal, with its own folder, memory and role. Michael routes the work; sensitive decisions (money, deletions) go to a "Needs you" board. IMAP mailboxes, Google Calendar and Drive, Claude connectors. Everything stays local.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Utilisateur] --> B[Michael office manager]
  B --> C[Membres Claude Code]
  C --> D[Hive: dossier de fichiers]
  C --> E[Mailboxes IMAP]
  B --> F[Needs you board]
```

## Trying it
```bash
git clone https://github.com/agentvivekkumar/dontbemichael.git
cd dontbemichael
npm install
npm run dev
```

## Cost and gotchas
A Claude plan (the Max plan is advised for continuous use) or an Anthropic API key. Once a week, the application sends name, city and business type to PostHog; automatic crash reports. On Windows, shell commands are not restricted to folders.

## What it is not
Not a development tool: it targets running a small business. No Outlook or Microsoft 365. English-only interface.

## Alternatives
No alternative named in the README.

## For you
Ignore: a consumer product for small-business owners, with mandatory telemetry and nothing for a data / AI / MLOps profile, apart from the multi-agent coordination practice.
