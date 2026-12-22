# nanozuki/tabby.nvim

> **Tabline** configurable in Lua for Neovim, aimed at people who work with tabs.

## The problem
The native tabline is poor, and "bufferlines" list open files rather than tabs. Organising several window spaces becomes painful.

## What it actually does
A Lua render function receives a `line` object (tabs, windows, buffers) and returns coloured nodes. The plugin adds tab renaming, a window picker and a single-key jump mode. Five presets save you from writing the function yourself.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/tabby.vim"] --> IN["lua/tabby/init.lua"]
  IN --> TL["lua/tabby/tabline.lua"]
  PRE["presets.lua"] --> TL
  TL --> TB["feature/tabs.lua"]
  TL --> WN["feature/wins.lua"]
  TL --> BL["module/builder.lua"]
  BL --> RN["module/render.lua"]
  RN --> HL["module/highlight.lua"]
```

## Trying it
```bash
make play
make clear-play
```
From the cloned repository, with the configuration placed in `playground/config.lua`.

## Cost and gotchas
Free. File icons require nvim-web-devicons or mini.icons, and the presets require a Nerd Font.

## What it is not
It is not a bufferline: it shows tabs containing windows. The next major version (v3) is to remove the deprecated APIs and the vimscript.

## Alternatives
None compared in the README.

## For you
Worth watching if you code in Neovim with several tabs; unrelated to data or MLOps work, it is an editor comfort.
