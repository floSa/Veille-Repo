# gaozhangmin/aliyunpan

> **Media player and manager unifying personal clouds, local files and Jellyfin servers.**

## The problem
Media scattered across several clouds and servers means juggling applications.

## What it actually does
Manages files on many clouds, mainly Chinese ones, plus WebDAV and local folders.
Plays videos, music and books with metadata.
Provides `clouddrive-cli`, also an MCP server, with dry-run for agents.

## How it is wired
```mermaid
flowchart TD
  SRC["tauri-app/src"] --> RUST["src-tauri"]
  SRC --> NAT["native host.mjs"]
  BIN["cli.mjs et mcp.mjs"] --> CORE["core authStore"]
  CORE --> PROV["providers"]
  SKILL["SKILL.md"] --> BIN
```

## Trying it
```bash
pnpm install
pnpm dev
pnpm run test:clouddrive-cli
```

## Cost and gotchas
Free base; Pro for the built-in AI, and third-party API costs if you plug in your key. Node 22.12 minimum.
`pnpm run build` automatically increments the version.

## What it is not
Not a storage service.
The Apple App Store versions are a different client from this repository.

## Alternatives
liupan1890/aliyunpan: the original project.

## For you
Skip it unless you use these clouds; only the CLI exposed as MCP with dry-run is worth a look as an example of an agent tool.
