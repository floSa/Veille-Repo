# jxl-community/jxl-community.github.io

> **JPEG XL community site** (jpegxl.info), with demos and a WebAssembly fallback decoder.

## The problem
Browsers without native support do not display JPEG XL, and the format is poorly documented.

## What it actually does
Static Astro site with Pagefind search and a software directory.
A polyfill decodes the `.jxl` files the browser rejects.
A demo compares the rendering of five formats on partial download.

## How it is wired
```mermaid
flowchart TD
  D["src/data"] --> P["src/pages"]
  C["src/components"] --> P
  W["tools/jxl-wasm"] --> R["public/resources"]
  R --> P
  I["public/ProgressiveDemoImages"] --> P
```

## Trying it
```bash
npm ci
npm run dev
npm run build
```

## Cost and gotchas
Node 22.23.4 or newer. Content under CC-BY-4.0: attribution required.

## What it is not
Not the format's reference implementation.
The WebP demo stays empty in autoplay.

## Alternatives
Not documented.

## For you
Watch as a source on image compression if you store large image sets; the site is not a tool.
