# MiniMax-AI/minimax-code

> Terminal coding agent (`mcode`) with an SDK and ACP server, usable with MiniMax or your own OpenAI, Anthropic, Gemini key.

## The problem
Coding agents reread a context that grows every turn and bill more and more tokens.

## What it actually does
A terminal interface, a headless CI mode (`mcode exec`, `exec review`), TypeScript and Python SDKs, an ACP server for Zed, JetBrains, Neovim. Tool calls go through JavaScript in a QuickJS WebAssembly sandbox (`run_code`) to batch reads and searches, with context compaction. Sub-agents, background tasks up to 24 h, MCP with OAuth, plugins, hooks, OS sandbox. A "Bunny" coordinator in preview, disabled by default in production. The technical report claims 57% fewer tokens than Claude Code at equal quality.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart TD
  A[TUI exec ACP] --> B[CliService]
  B --> C[local-runtime-v2]
  C --> D[harness agent-core]
  D --> E[Fournisseurs de modèles]
  D --> F[Outils sandbox run_code]
  C --> G[Bunny SQLite]
```

## Trying it
```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
mcode login --region global
mcode "Find a failing test, fix the implementation, and run the relevant tests."
mcode exec review --cwd /path/to/repo -o review-report.md
```

## Cost and gotchas
MiniMax account with credits (Token Plan) or a provider API key; model calls may be billed. Node 22.19+ for npm. `curl | bash` installer. 253 open issues.

## What it is not
Not a model: it is the harness. The 57% figure comes from the vendor's report on 230 tasks, not reproduced here.

## Alternatives
Claude Code, cited in the README as the quality reference: more widespread, but the report claims a token cost almost double.

## For you
Worth watching: the Python SDK and `exec` mode in CI are usable for automation, and the context compaction deserves a read, but validate on your own repos.
