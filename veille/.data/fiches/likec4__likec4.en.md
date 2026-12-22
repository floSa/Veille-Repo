# likec4/likec4

> **Architecture modelling language** that generates up-to-date diagrams from code.

## The problem
Hand-drawn diagrams quickly drift from the real system.
C4 and its tools impose a notation that is sometimes too rigid.

## What it actually does
A DSL, inspired by C4 and Structurizr, describes elements, relationships and customisable nested levels.
The CLI previews, builds a site and exports to Mermaid, PlantUML, D2, Draw.io, Markdown or JSON.
VS Code extension and MCP server for AI clients.

## How it is wired
```mermaid
flowchart TD
  G["like-c4.langium"] --> LS["Language server"]
  LS --> MB["model-builder.ts"]
  MB --> CM["LikeC4Model.ts"]
  CM --> VC["compute-view.ts"]
  VC --> GV["GraphvizLayoter.ts"]
  GV --> RD["ReactLikeC4.tsx"]
  MCP["MCP server"] --> LS
```

## Trying it
```bash
npx likec4 start
```

## Cost and gotchas
Free, MIT licence; Node is required. Layout goes through Graphviz, native or WASM.
The DSL is specific to the tool: the model has to be maintained by hand.

## What it is not
It does not infer the architecture from your code: you describe it.
It is not a freeform drawing editor.

## Alternatives
Structurizr: direct inspiration, stricter C4 notation.

## For you
Worth watching: documenting an ML pipeline as versioned text, queryable by an agent through MCP, deserves a try.
