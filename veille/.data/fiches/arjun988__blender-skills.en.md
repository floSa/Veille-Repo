# arjun988/blender-skills

> Ninety-five agent skills that drive Blender via MCP, for 3D artists and game developers.

## The problem
Asking an agent to model, texture and export an asset requires explaining every step of the Blender pipeline to it.

## What it actually does
A bundle of skills (modeling, UV, materials, rigging, styles, Unity/Unreal/Godot export) orchestrated by the blender-director skill, which chains the others. Actions go through the BlenderMCP addon in an open Blender. Compatible with Cursor, Claude Code, Kiro and Codex. The meshy-3d skill generates assets via the Meshy API.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  AG["Agent (Claude Code, Cursor...)"] --> DIR["blender-director"]
  DIR --> SK[".claude/skills/"]
  AG --> MCP[".mcp.json"]
  MCP --> ADD["addon BlenderMCP"]
  ADD --> BL["Blender"]
```

## Trying it
```bash
git clone https://github.com/arjun988/blender-skills.git
cp -r blender-skills/.claude/skills /path/to/your/project/.claude/skills/
```

## Cost and gotchas
Blender, uv and the BlenderMCP addon are required (outside the standard prerequisites list). Meshy requires `MESHY_API_KEY` and consumes paid credits. License not declared; the marketplace listing is "under review".

## What it is not
It is not a rendering tool: Blender must be running. The number of skills (95) says nothing about their quality, which has not been measured.

## Alternatives
No alternative named in the README.

## For you
Ignore: 3D and gaming domain, unrelated to a data / AI / MLOps profile, and a one-person project with no clear license.
