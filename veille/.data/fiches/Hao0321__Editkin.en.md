# Hao0321/Editkin

> Local video editor with an editable timeline and structured commands that an AI agent can drive.

## The problem
An AI agent can decide on an edit but has no local, editable and auditable editing engine to apply it.

## What it actually does
A "local-first" video editor with a timeline, a shared editing graph (EditGraph) and local MCP tools. An agent (Codex, Claude Code) reads the Video Autopilot Kit, prepares, audits then applies a v4 plan and launches the render. The web version does not render video: it only exports the JSON. Rendering, Whisper and FFmpeg require the desktop build.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Agent MCP"] --> B["npm run mcp"]
  K["Video Autopilot Kit SKILL.md"] --> A
  B --> C["EditGraph"]
  C --> D["Timeline UI"]
  C --> E["Rendu desktop"]
```

## Trying it
```bash
npm ci
npm test
npm run build
npm run dev
```

## Cost and gotchas
Node.js 22.13 or later. The desktop build additionally requires stable Rust and media runtimes that are not provided. Sources stop at 0.15.0: from 0.16.0, Editkin becomes proprietary (free), installer in Releases.

## What it is not
Not a ready-to-use editor: neither a signed installer nor the media runtimes are in this repository. The maintainer's private creative packs are absent. The repository is frozen, with no updates.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: driving an editor through MCP is a good illustration of a tooled agent, but the open code is frozen and follow-up is proprietary.
