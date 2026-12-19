# d2lang/d2

> Scripting language that turns text into diagrams, for documentation and technical teams.

## The problem
Diagrams drawn with a mouse are hard to version, review and regenerate.

## What it actually does
Write `x -> y -> z` in a `.d2` file and produce an SVG with `d2 hello.d2`. Live preview, a validation command with JSON output, a Go and JavaScript library. Provides an MCP server, an agent skill and a Claude Code plugin so agents can write and render diagrams.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  F["Fichier .d2"] --> V["d2 validate"]
  F --> CLI["CLI d2"]
  CLI --> SVG["Sortie SVG"]
  LIB["d2lib Go ou @d2lang/d2"] --> SVG
  MCP["d2 mcp"] --> CLI
```

## Trying it
```bash
curl -fsSL https://d2lang.com/install.sh | sh -s --
d2 hello.d2
d2 validate hello.d2
d2 --watch hello.d2
uvx d2lang mcp
```

## Cost and gotchas
Free, MPL-2.0. The install script is run via `curl | sh`. No telemetry according to the README, apart from a periodic version check on GitHub.

## What it is not
Not a graphical drawing tool: everything goes through text. No live rendering in a browser without running `--watch`.

## Alternatives
The README points to text-to-diagram.com to compare other text-to-diagram tools, without naming any.

## For you
Watch: useful for sketching MLOps pipelines in docs, with an MCP ready for agents.
