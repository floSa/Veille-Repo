# GTAI-1/flow-mcp

> MCP server that drives Google Flow through Chrome to generate images and videos from Claude or Codex.

## The problem
Google Flow is operated by hand in the browser; the pay-as-you-go video API costs more than the free credits of the account.

## What it actually does
A local program that opens its own Chrome, logs in with your session and clicks the real Flow buttons through the DevTools protocol. MCP tools to generate, extend, download and edit shots, create characters, narrate (local Kokoro) and subtitle (whisper.cpp). A local panel, `npm run studio`, mirrors the interface.

## How it is wired
```mermaid
flowchart LR
  A[Claude / Codex] -->|stdio| B[flow-mcp dist/index.js]
  B -->|Chrome DevTools Protocol| C[Chrome profil dédié]
  C --> D[Google Flow]
  B --> E[FFmpeg / whisper.cpp]
  B --> F[Studio 127.0.0.1:8787]
```

## Trying it
```bash
git clone https://github.com/GTAI-1/flow-mcp.git
cd flow-mcp
npm install
npm run build
npm run login
claude mcp add --scope user flow -- node /absolute/path/to/flow-mcp/dist/index.js
```

## Cost and gotchas
Node 22+, Chrome, Google account. 50 free credits per day; paid plans add more. A `max_credits` cap (25 by default) protects the bill. Screen must stay on.

## What it is not
Not an API: it automates the interface and may break if Flow changes. Windows not tested on a real PC, Codex and Antigravity not tried. ChatGPT cannot use it.

## Alternatives
No alternative named in the README.

## For you
To watch: useful if you produce generative video with Claude, but fragile by design, since it depends on Google's site.
