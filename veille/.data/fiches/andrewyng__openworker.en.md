# andrewyng/openworker

> **Desktop AI assistant** with approvals and sandbox, plus an SDK for building agents.

## The problem
An agent acting on files and tools without control or trace is risky.

## What it actually does
The application produces documents, reviews code, scans for security issues, acts through more than 25 connectors and MCP, and can be scheduled. Actions are subject to approval, logged, and can be isolated with OpenShell. Cloud or local models. The Harness SDK relies on a Rust engine.

## How it is wired
```mermaid
flowchart TD
  GUI["surfaces/gui"] --> CW["coworker/"]
  CW --> PRV["coworker/providers"]
  CW --> CNX["coworker/connectors"]
  SDK["harness/typescript-sdk"] --> RT["harness/runtime Rust"]
  RT --> PG["store-postgres"]
  TS["tests/"] --> CW
```

## Trying it
```sh
npm install @openworkerai/harness-sdk
git clone https://github.com/andrewyng/openworker
cd openworker
bash packaging/setup_dev_env.sh
```

## Cost and gotchas
API key at your expense, unless using a local model via Ollama. From source: Python 3.10+, Node 20+, Rust for the shell. The Windows version is not signed. A cloud service brokers OAuth connections.

## What it is not
Open beta, not a stabilised product. The automatic reviewer's verdicts are judgments, not guarantees.

## Alternatives
- andrewyng/aisuite: the underlying library for building your own harness.

## For you
Keep an eye on it as an approval and audit architecture reference for your own agents, while it is still in beta.
