# dembrandt/dembrandt

> CLI and MCP server that extract a website's design system, for designers and front-end developers.

## The problem
Reconstructing a site's colors, typefaces, spacing and shadows means digging through the CSS by hand, with no way to check that a production release hasn't caused the tokens to drift.

## What it actually does
Playwright renders the page, Dembrandt reads the computed styles in the DOM and outputs colors, typography, spacing, borders, shadows, motion and components. Outputs: W3C tokens (DTCG), Tailwind v4 theme, shadcn theme, DESIGN.md, HTML report, PDF. A `--compare` mode fails in CI when tokens drift. An MCP server exposes the same extractions to agents.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[URL du site] --> B[Playwright Chromium]
  B --> C[Styles calculés du DOM]
  C --> D[Analyse tokens et confiance]
  D --> E[Exports DTCG Tailwind shadcn]
  D --> F[Compare baseline en CI]
  D --> G[Serveur MCP]
```

## Trying it
```bash
npm install -g dembrandt
dembrandt dembrandt.com
dembrandt dembrandt.com --dtcg
claude mcp add --transport stdio dembrandt -- npx -y dembrandt mcp
```

## Cost and gotchas
Free. Node 20+ and a Chromium downloaded on first run (to be installed by hand for the MCP server). The `--key` option sends extractions to an account on the beta app; without it nothing leaves your machine. Respect the terms of use of the targeted sites.

## What it is not
Does not read canvas or WebGL sites, does not detect dark mode without an option, does not see states that require a pointer path or a timer. It is not a tool for copying a brand identity.

## Alternatives
No alternative cited in the README (dembrandt-skills is a complement).

## For you
Watch: outside the data / AI core, but the MCP server and the DESIGN.md output are useful if you build interfaces for your demos or dashboards.
