# Zephyruso/zashboard

> **Web dashboard to drive a Clash or mihomo proxy**, intended for their users.

## The problem
A proxy core is managed through APIs and configuration files, with no view of connections or nodes.

## What it actually does
Vue 3 interface: proxies, speed tests, connections, rules, logs, charts.
Connects to the Clash API, installable as a PWA.
Distributed as static files, online or as a Docker image; sing-box support has been removed.

## How it is wired
```mermaid
flowchart TD
  M["src/main.ts"] --> R["src/router/index.ts"]
  R --> P["ProxiesPage.vue"]
  P --> ST["src/store/proxies.ts"]
  ST --> AS["assembly/backend.ts"]
  AS --> API["src/api/clash.ts"]
  API --> BK["Clash ou mihomo"]
```

## Trying it
```bash
docker run -d -p 80:80 ghcr.io/zephyruso/zashboard:latest
```

## Cost and gotchas
Free; a mihomo or Clash backend is essential. The secret can be passed in the URL, and therefore end up in the browser history.

## What it is not
Not a proxy: it routes no traffic. A backend API exposed without a secret remains a risk.

## Alternatives
None named in the README.

## For you
Skip it unless you already run mihomo: a personal network interface, outside data and MLOps.
