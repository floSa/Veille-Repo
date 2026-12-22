# octos-org/octos

> **AI agent core** in Rust, embeddable or driven by protocol, for application developers.

## The problem
Building an agent forces you to rewrite the execution loop, context, memory, tools and recovery after interruption. Existing harnesses are often tied to an interface.

## What it actually does
Separate crates cover agent, memory, models with provider failover, plugins and workflows. The core is embedded (Rust, C ABI, Python, Swift, Kotlin) or hosted behind OUP, a JSON-RPC protocol over WebSocket or stdio: sessions, approvals, compaction, sub-agents, goals.

## How it is wired
```mermaid
flowchart TD
  DASH["dashboard - React"] --> CLI["octos-cli - hôte OUP"]
  SPEC["spécification OUP"] --> CLI
  CLI --> AG["octos-agent"]
  AG --> LLM["octos-llm"]
  AG --> RES["octos-research"]
  AG --> SK["app-skills"]
  DOCK["Dockerfile et compose.yml"] --> CLI
```

## Trying it
```bash
cargo build --release -p octos-agent
cargo build --release -p octos-ffi
```

## Cost and gotchas
You bring the model providers, so the bill is yours. Rust compilation; the PPTX skill requires Python and LibreOffice separately. RISC-V not verified. Several methods depend on the transport and negotiated features.

## What it is not
It is not a ready-to-use code assistant: for that, Octoscode or Octoscode Web. Cancelling a conversation turn does not undo changes on disk. A young project (March 2026) whose pipeline engine was recently removed.

## Alternatives
No competitor compared in the README.

## For you
Watch: an agent harness with a supervision protocol is of interest to an AI engineer, but the project's youth and the cost of Rust integration argue for waiting.
