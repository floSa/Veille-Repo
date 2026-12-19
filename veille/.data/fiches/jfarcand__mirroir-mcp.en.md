# jfarcand/mirroir-mcp

> MCP server that lets an agent drive your real iPhone through macOS iPhone Mirroring.

## The problem
An agent cannot use the already-signed-in apps on your iPhone; iOS forbids one app from driving another.

## What it actually does
Goes through iPhone Mirroring on macOS 15 to tap, type, swipe and read the screen (local OCR by default). 47 MCP tools. An exploration becomes a skill, compiled into a model-free replay for CI. Read-only by default.

## How it is wired
Mermaid based on the README diagram, simplified.

```mermaid
flowchart LR
    A["Agent MCP"] --> M["mirroir"]
    M --> I["iPhone Mirroring"]
    I --> P["Ton iPhone"]
    M --> S["SKILL.md"]
    S --> R["Rejeu compilé sans LLM"]
```

## Trying it
```bash
npx -y mirroir-mcp install
npx -y mirroir-mcp doctor
brew tap jfarcand/tap && brew install mirroir-mcp
```

## Cost and gotchas
Free; you need a Mac running macOS 15 and a connected iPhone. Relay mode (beta announced for January 2027) goes through a third-party service. The only network request by default: a daily version check.

## What it is not
Not risk-free automation: the agent acts on your real phone. Send actions wait for your approval, but prompt injection remains possible.

## Alternatives
No alternative named in the README.

## For you
Watch: useful for testing mobile apps or automating by agent, but requires a Mac and caution.
