# netptop/siteproxy

> Self-hosted web proxy that relays sites through a protected URL, for personal use.

## The problem
Some sites are unreachable from a given network, and configuring a VPN client is not always possible.

## What it actually does
The browser calls the proxy URL, whose prefix serves as a password, and the server relays the request.
It deploys on a VPS with Node, with Docker or on Cloudflare.
It also integrates access to models via Duck.ai.

## How it is wired
```mermaid
flowchart TD
  user["Navigateur"] --> bun["bundle.mjs"]
  user --> cfw["cf_www.netptop.com_worker.js"]
  cfg["config.json"] --> bun
  wr["wrangler.jsonc"] --> cfw
  dock["Dockerfile"] --> bun
  bun --> home["index_www.netptop.com.html"]
```

## Trying it
```bash
git clone https://github.com/netptop/siteproxy.git
cd siteproxy
node bundle.mjs
```

## Cost and gotchas
You need an HTTPS domain and a VPS or Cloudflare; some sites block Cloudflare's addresses.
The README states that the code is obfuscated: credentials pass through it with no simple way to audit.

## What it is not
Not a VPN nor a guarantee of anonymity.
Not readable, auditable source code.

## Alternatives
None named in the README.

## For you
Skip it: obfuscated code handling connections, a risk with no benefit for data or AI work.
