# IRNova/Nova-Proxy

> An anti-censorship proxy with an admin panel, deployed on your Cloudflare Workers account.

## The problem
In countries with filtering, access to the open web is blocked and shared servers are unreliable.

## What it actually does
A single Worker serves the panel and the proxy (VLESS, Trojan, Shadowsocks).
Creates users with quota, expiry and a personal subscription link.
Can also be driven by a Telegram bot and searches in the browser for fast Cloudflare addresses.

## How it is wired
```mermaid
flowchart TD
  W["_worker.js"] --> PAN["panneau admin"]
  W --> PRX["proxy"]
  TOML["wrangler.toml"] --> W
  TOML --> KV["KV et D1"]
  W --> BOT["bot Telegram"]
```

## Trying it
```bash
npm install -g wrangler
wrangler login
npm ci
npm run deploy
```

## Cost and gotchas
The limits of the Cloudflare free plan apply; UDP calls require WARP or a dedicated server.
Subscription links are as good as passwords, and use must comply with the law.

## What it is not
Not a managed service: everyone runs their own instance.
The diagram provided shows only one code file, which is hard to audit.

## Alternatives
No alternative named in the README.

## For you
Skip it: an anti-censorship tool outside your job, which exposes your Cloudflare account.
