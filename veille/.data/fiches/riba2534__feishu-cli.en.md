# riba2534/feishu-cli

> **CLI for the Feishu platform**, designed for AI agents, with Markdown conversion.

## The problem
An agent cannot easily write to Feishu: the block-based API is tedious.

## What it actually does
Converts Markdown to Feishu documents and back, renders Mermaid and PlantUML as whiteboards, covers messages, spreadsheets, calendar, tasks and mail. Provides skills for Claude Code, structured outputs and a `--dry-run`.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> R["cmd/root.go"]
  R --> I["import_markdown.go"]
  I --> CV["markdown_to_block.go"]
  R --> API["client.go"]
  R --> AU["oauth.go"]
  API --> F["Feishu Open Platform"]
```

## Trying it
```bash
go install github.com/riba2534/feishu-cli@latest
feishu-cli config create-app --save
feishu-cli doc import README.md --title "Mon document"
```

## Cost and gotchas
A Feishu account and an app with permissions to grant. An agent with broad rights can send or delete: limit the scopes. Documentation in Chinese.

## What it is not
Not a tool for Slack or Google Docs. The so-called lossless conversion and success rates come from the author; diagrams may fall back to code blocks.

## Alternatives
No alternative named in the README.

## For you
Skip it if your team does not use Feishu; otherwise its agent-oriented design is worth a look.
