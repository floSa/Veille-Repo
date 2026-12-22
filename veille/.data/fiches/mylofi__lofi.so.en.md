# mylofi/lofi.so

> **Directory of local-first resources** published on lofi.so, for application developers.

## The problem
Resources on local-first software are scattered across articles and libraries.

## What it actually does
Presents a directory, a blog and learning pages in SvelteKit.
The data comes from JSON and Markdown files with built-in search.
A chat route calls Gemini with KV storage, on Cloudflare.

## How it is wired
```mermaid
flowchart TD
  CJ["content.json"] --> RT["src/routes"]
  RT --> CP["components"]
  CP --> AC["api/chat/+server.ts"]
  AC --> GM["utils/gemini.ts"]
  AC --> KV["server/kv.ts"]
  WR["wrangler.toml"] --> AC
```

## Trying it
```bash
npm install
npm run dev
npm run build
```

## Cost and gotchas
Node required; the chat assumes a Gemini key according to the code. No declared license.

## What it is not
It is not a synchronisation library.
It is not a royalty-free template.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it as a monitoring source if you are considering an offline application; the code itself brings you little.
