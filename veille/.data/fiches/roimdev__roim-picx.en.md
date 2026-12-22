# roimdev/roim-picx

> **Self-deployed image host on Cloudflare, for individuals who want their own storage.**

## The problem
Free image hosts can delete or restrict files.

## What it actually does
Vue 3 interface and Hono API on Pages Functions: batch upload, folders, albums, protected sharing, expiration.
Stores files in R2, metadata in D1, sessions in KV.
Login by token, GitHub, Google or Steam; Hugging Face storage as an option.

## How it is wired
```mermaid
flowchart TD
  VW["UploadImages.vue"] --> RQ["utils/request.ts"]
  RQ --> RO["functions/rest route.ts"]
  RO --> AU["middleware/auth.ts"]
  AU --> UP["routes/upload.ts"]
  UP --> ST["storage.ts"]
  ST --> R2["R2 et D1"]
```

## Trying it
```bash
npx wrangler d1 execute <YOUR_DATABASE_NAME> --remote --file=./migrations/0001_init.sql
```
The rest is done by forking and creating a Cloudflare Pages project.

## Cost and gotchas
Announced free quotas: 10 GB, 100,000 hits per day; beyond that, Cloudflare billing.
The public demo erases its data and must not be used in production.

## What it is not
Not a server to host at home: everything relies on Cloudflare.
The documentation is in Chinese.

## Alternatives
- realByg/cfworker-kv-image-hosting: simpler version on Workers KV, cited as inspiration.

## For you
Watch: a compact example of R2, D1 and serverless functions, reusable for serving artifacts.
