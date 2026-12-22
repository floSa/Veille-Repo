# AykutSarac/jsoncrack.com

> **Editor and visualizer** that turns JSON, YAML, CSV or XML into interactive graphs.

## The problem
JSON nested several levels deep is unreadable as raw text.

## What it actually does
Displays data as a graph or tree, converts between formats and validates.
Generates TypeScript, Go, Kotlin, Rust types and JSON Schema.
Runs jq and JSON path queries, exports to PNG, JPEG or SVG.
Processing is local according to the README; also exists as a VS Code and Chrome extension.

## How it is wired
```mermaid
flowchart TD
  A["Next.js Pages"] --> B["Layout Components"]
  B --> E["Editor"]
  B --> G["GraphView"]
  E --> R["Reaflow"]
  E --> MO["Monaco Editor"]
  E --> S["store"]
```

## Trying it
```bash
git clone https://github.com/AykutSarac/jsoncrack.com.git
cd jsoncrack.com
pnpm install
pnpm dev:www
```

## Cost and gotchas
Locally: Node 24 and pnpm 10, or Docker in `apps/www`. The number of nodes is limited, adjustable through `NEXT_PUBLIC_NODE_LIMIT`.

## What it is not
Not a tool for analyzing large volumes: the node limit applies. Read `LICENSE` before redistributing the code.

## Alternatives
None named in the README.

## For you
Worth watching: handy for understanding the structure of an API response, useless on large datasets.
