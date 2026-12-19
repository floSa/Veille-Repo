# ffroliva/gflow-cli

> MCP server and command line that automate Google Flow to generate Veo videos and images.

## The problem
Google Flow is driven through a web interface, which is impractical for agents or scripts.

## What it actually does
The browser is only used to produce the reCAPTCHA token; after that, requests go out over direct HTTP. 39 MCP tools and more than 70 commands: video (Veo 3.1, Omni), images (Nano Banana), extension, upscale, characters, batches. A `--no-spend` mode removes the paid tools.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Agent / terminal"] --> B["gflow (CLI + MCP)"]
  B --> C["Navigateur headless : jeton reCAPTCHA"]
  B --> D["HTTP direct vers Flow"]
  D --> E["Vidéos / images"]
```

## Trying it
```bash
uv tool install gflow-cli
uv tool run --from gflow-cli playwright install chromium
gflow auth login --browser chrome
gflow mcp setup
gflow image t2i "a hot air balloon over Tokyo at sunrise"
```

## Cost and gotchas
Google account with access to Flow, Chrome, Python 3.11+. Video consumes your Flow credits; images use a daily quota. Independent project, not affiliated with Google: check the terms of use for your account. A weekly telemetry exists. The README provided is truncated.

## What it is not
Not an official Google API. Several commands still require a visible browser window. Transport measurements were made on Windows only.

## Alternatives
GTAI-1/flow-mcp, ByteLandTechnology/flow-mcp, kodelyx/flow-agent, swissmarley/gflow-cli and crisng95/flowkit, compared in the README.

## For you
Worth watching: handy for plugging Veo into an agent, but fragile (depends on an unofficial Google interface) and risky for your account.
