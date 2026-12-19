# frank890417/taiwan-md

> Open knowledge base about Taiwan, in 13 languages, with an MCP connector and CLI for assistants.

## The problem
AIs describe Taiwan in a fragmentary way; there is no structured, cited, machine-readable source.

## What it actually does
More than 1,400 articles in Traditional Chinese (the reference source), projected into 13 languages. Astro site, D3 knowledge graph, `npx taiwanmd` CLI, local MCP server with no API key, Claude Code plugin for contributing. A scanner detects hollow AI-generated text and missing citations.

## How it is wired
```mermaid
flowchart LR
  A[knowledge/ source zh-TW] --> B[scripts/core/sync.sh]
  B --> C[src/content/ langues]
  C --> D[Site Astro]
  A --> E[cli/ taiwanmd + MCP]
  A --> F[llms.txt / API JSON]
```

## Trying it
```bash
npx taiwanmd
claude mcp add taiwanmd -- npx -y taiwanmd mcp serve
git clone https://github.com/frank890417/taiwan-md.git
cd taiwan-md
npm install
npm run dev
```

## Cost and gotchas
Node (or Bun) for the CLI and local development. No license detected by GitHub, whereas the README announces CC BY-SA 4.0 for the content: check before reusing the code.

## What it is not
Not a neutral encyclopedia: the README speaks of a curated literary exhibition with an editorial stance (imposed terminology). Part of the text is AI-generated or AI-translated.

## Alternatives
No alternative named in the README, apart from Wikipedia, which is set aside as a model.

## For you
Ignore: regional cultural content with no direct use in data or MLOps; the MCP architecture alone does not justify following the repo.
