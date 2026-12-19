# Automaat/lightroom-mcp

> MCP server that lets Claude and other assistants drive an Adobe Lightroom Classic catalog.

## The problem
Sorting, rating, keywording, editing and exporting a large photo catalog is done by hand in Lightroom.

## What it actually does
A Lua plug-in inside Lightroom Classic opens a local server. The MCP server (npm, `.mcpb` or binary) relays tools: search, ratings, keywords, collections, develop settings, masks, import and export. Tool groups must be enabled, with a read-only mode and a list of catalogs allowed for writing.

## How it is wired
```mermaid
flowchart LR
    A["Client IA : Claude, Codex, Cursor"] --> B["Serveur MCP npm"]
    B --> C["Plug-in Lua : Lightroom Classic"]
    C --> D["Catalogue photo"]
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
```bash
claude mcp add lightroom -- npx -y @mskalski/lightroom-mcp
codex mcp add lightroom -- npx -y @mskalski/lightroom-mcp
npx -y @mskalski/lightroom-mcp install-plugin
```

## Cost and gotchas
Free, but it requires Lightroom Classic (Adobe, paid) on macOS or Windows and Node 20 or later. You must restart Lightroom then start the server in the plug-in manager. The macOS binary is unsigned.

## What it is not
Not an independent automatic editing tool: it drives Lightroom. Write actions really modify the catalog.

## Alternatives
No alternative named in the README.

## For you
Ignore: only useful if you manage a Lightroom catalog; this is not data, AI or MLOps work, even if the MCP pattern is instructive.
