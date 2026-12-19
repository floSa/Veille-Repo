# davidondrej/cloudroom

> Desktop app and Rust service that run any coding agent in a cloud sandbox.

## The problem
Command-line coding agents stop when the computer sleeps, and each vendor only hosts its own agent.

## What it actually does
Each cloud chat thread has its own sandbox and Git branch. The Rust core keeps the native history of each harness (7 harnesses, 4 protocols): a session can move from the Mac to the cloud ("Teleport"). Self-hostable on Ubuntu 24.04.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["gui/ (app)"] --> B["core/ (Rust)"]
  B --> C["Sandbox par thread"]
  C --> D["Harnais : Claude Code, Codex, Pi, OpenCode"]
  B --> E["Historique enregistré"]
```

## Trying it
```bash
curl -fsSL https://cloudroom.dev/install.sh -o install.sh
sudo bash install.sh
# build du cœur :
cd core
cargo build --locked --release
cargo test --locked --all-targets
```

## Cost and gotchas
Rust 1.89+ to build. The harnesses keep their own login or API. Hosted offering on cloudroom.dev: pricing not documented. The app sends usage statistics (can be disabled: `CLOUDROOM_TELEMETRY=false` or `DO_NOT_TRACK=1`).

## What it is not
Not a new agent: it wraps existing agents. Agents run without approval prompts: one trusted user per machine.

## Alternatives
Claude Code on the web (Claude Code only) and Codex cloud (Codex only), cited in the README.

## For you
Watch: useful for running long agents off your own machine, but a recent single-person project and agents with no approval safeguards.
