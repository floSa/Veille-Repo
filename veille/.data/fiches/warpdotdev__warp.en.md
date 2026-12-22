# warpdotdev/warp

> **An agentic development environment born from a terminal, with a built-in or external agent.**

## The problem
Driving a coding agent in a classic terminal mixes up output, modified files and history.
Moving from one agent to another means juggling several tools.

## What it actually does
The user types a request in the terminal; a controller records the conversation and triggers actions.
These launch agents (built-in, Claude Code, Codex, Gemini CLI), MCP tools or file edits.
Accepted changes are written to disk, with authentication and remote server integrations.

## How it is wired
```mermaid
flowchart TD
  UI["block.rs"] --> CTRL["controller.rs"]
  CTRL --> HIST["history_model.rs"]
  CTRL --> EXEC["execute.rs"]
  EXEC --> SDK["runner.rs"]
  SDK --> HARN["harness/mod.rs"]
  EXEC --> MCP["mcp/manager.rs"]
  EXEC --> DIFF["diff_storage.rs"]
```

## Trying it
```bash
./script/bootstrap
./script/run
./script/presubmit
```
Otherwise, download the application from the project's site.

## Cost and gotchas
The README offers early access and credits for Warp Factories: part of the offering is commercial, pricing is not documented here.
The code is under AGPL v3, except the interface crates `warpui_core` and `warpui`, under MIT.

## What it is not
It is neither a plain terminal nor a model: external agents keep their own keys and bills.
The Warp Factories presented are a separate infrastructure, still in early access.

## Alternatives
- Alacritty (alacritty/alacritty): terminal without an agent, cited as a dependency of the project.

## For you
Worth watching: agent orchestration and MCP support are of interest to an AI profile, but the AGPL and the hosted part call for a check before use at work.
