# obsidianmd/obsidian-skills

> Seven agent skills to write Obsidian Markdown, Bases and canvases, and to drive a vault.

## The problem
An agent does not always know Obsidian's own syntax (wikilinks, callouts, properties, Bases) and produces it incorrectly.

## What it actually does
The repository provides skills following the Agent Skills specification: obsidian-markdown, obsidian-bases, json-canvas, obsidian-cli, obsidian-headless, defuddle (extracting clean Markdown from web pages) and knap (Markdown templates from JSON or CSV). Installable as a plugin for Claude, Codex, Cursor, Kiro, Hermes, OpenClaw and others.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Agent (Claude Code, Codex...)"] --> P["plugin obsidian"]
  P --> S["plugins/obsidian/skills/"]
  S --> M["obsidian-markdown"]
  S --> B["obsidian-bases"]
  S --> C["obsidian-cli"]
  S --> D["defuddle"]
```

## Trying it
```bash
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
npx skills add https://github.com/obsidianmd/obsidian-skills
```

## Cost and gotchas
Free. The license is not declared in the catalog. The obsidian-cli skill assumes Obsidian and its CLI are installed; it does not work in Muse's cloud.

## What it is not
It is not Obsidian itself. It is not a search engine over the vault: these are instructions for the agent.

## Alternatives
No alternative named in the README.

## For you
Adopt if your notes vault is in Obsidian: official source, two-command installation, and it makes what the agent writes more reliable.
