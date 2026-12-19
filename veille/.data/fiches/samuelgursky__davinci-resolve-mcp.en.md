# samuelgursky/davinci-resolve-mcp

> MCP server that lets an AI assistant drive DaVinci Resolve through its official scripting API.

## The problem
Editing, sorting media, setting up rendering or color grading in Resolve is done by hand. An AI assistant has no way to act inside the software.

## What it actually does
Exposes Resolve's scripting API as MCP tools, with guarded helpers for editing, the media pool, rendering, markers, Fusion and Fairlight. Media analysis that does not touch the sources and a local control panel in the browser are added. The installer configures Claude Desktop, Claude Code, Cursor, VS Code, Codex CLI and others.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[Client MCP] --> B[Serveur MCP Python]
  B --> C[API de script Resolve]
  C --> D[DaVinci Resolve Studio]
  B --> E[Panneau de contrôle local]
  B --> F[ffmpeg et extras optionnels]
```

## Trying it
```bash
npx davinci-resolve-mcp setup
git clone https://github.com/samuelgursky/davinci-resolve-mcp.git
cd davinci-resolve-mcp
python install.py
python scripts/doctor.py
```

## Cost and gotchas
The server is free, but you need DaVinci Resolve Studio (paid); on the free edition, a fragile bridge exists for 21.0.x only. Python and ffmpeg required; Whisper, librosa, open_clip optional, with their own model weight licenses.

## What it is not
Not an automatic editor: it does not pick the best take (limit stated in the README). It ships no model.

## Alternatives
No alternative cited in the README.

## For you
Worth watching: the MCP architecture over a scripting API is a good example of an agent driving a professional tool, but it only matters if you edit video in Resolve Studio.
