# charmbracelet/mods

> **Command-line tool** that sends a program's output to an LLM.

## The problem
Otherwise, querying a model about command output requires copy and paste.

## What it actually does
Reads standard input, adds the prompt and displays the response, optionally as Markdown.
Compatible with OpenAI-style endpoints, LocalAI, Cohere, Groq, Gemini.
Conversations saved locally, custom roles, MCP servers.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.go"] --> M["mods.go"]
  M --> OA["internal/openai"]
  M --> AN["internal/anthropic"]
  OA --> STR["internal/stream"]
  M --> CACHE["internal/cache"]
  CACHE --> DB["db.go"]
  M --> MCP["mcp.go"]
```

## Trying it
```bash
brew install charmbracelet/tap/mods
mods --role shell list files in the current directory
```

## Cost and gotchas
API key at your expense, unless using a local model. Project stopped on March 9, 2026.

## What it is not
No longer maintained: no fixes to expect.

## Alternatives
Crush: the designated successor, via `crush run`.

## For you
Do not adopt an archived tool; look at Crush for the same use in a pipeline.
