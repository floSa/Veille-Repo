# zerebos/ghostty-config

> **Web configuration editor** for the Ghostty terminal, with live preview, for its users.

## The problem
Hand-editing a terminal's configuration file requires knowing every option and its syntax.

## What it actually does
Drives the settings through a typed schema derived from the Ghostty specification.
Exports only the values that differ from the defaults.
Offers themes, a keybinding builder, import, export and sharing by URL.
Simulates a terminal in the browser.

## How it is wired
```mermaid
flowchart TD
  REG["registry.ts"] --> UI["Item.svelte"]
  REG --> COD["codecs.ts"]
  UI --> STORE["config.svelte.ts"]
  STORE --> COD
  STORE --> PREV["InteractiveTerminalDom.svelte"]
  PREV --> EXEC["terminal/exec.ts"]
```

## Trying it
```bash
git clone https://github.com/zerebos/ghostty-config.git
cd ghostty-config
bun install
bun run dev
```

## Cost and gotchas
Free, hosted version available. Local development requires Bun.
The tool is announced as under active development.

## What it is not
Not a real terminal: the preview is a simulation.
It does not write directly to the configuration file.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful only if you use Ghostty; a typed schema generating an interface is a reusable idea.
