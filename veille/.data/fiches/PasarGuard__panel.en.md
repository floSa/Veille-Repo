# PasarGuard/panel

> **Web panel** for managing proxy accounts, for administrators of censorship circumvention servers.

## The problem
Managing hundreds of proxy accounts, their quotas and expiry dates by hand quickly becomes unmanageable.
Spreading the load over several servers complicates configuration further.

## What it actually does
FastAPI backend with a React dashboard, REST API, CLI and Telegram bot.
Manages users on Xray-core and WireGuard: VLESS, VMess, Trojan, Shadowsocks, Hysteria2.
Traffic, expiry and device limits, subscription links and QR codes.
Several nodes and several administrators with distinct rights.

## How it is wired
```mermaid
flowchart TD
  DASH["dashboard/src"] --> RTR["app/routers"]
  CLI["cli/"] --> RTR
  TG["app/telegram"] --> RTR
  MAIN["main.py"] --> FACT["app/app_factory.py"]
  FACT --> RTR
  RTR --> MODL["app/models"]
  MODL --> DBD["app/db"]
```

## Trying it
```bash
sudo bash -c "$(curl -fsSL https://github.com/PasarGuard/scripts/raw/main/pasarguard.sh)" @ install
pasarguard cli generate-temp-key
```

## Cost and gotchas
Free, but you need a server, an SSL certificate for the dashboard and a database (SQLite to TimescaleDB).
The install script runs as root from a remote URL: read it first.

## What it is not
It is not a turnkey VPN or a server provider.
Operating a proxy may be regulated by law depending on the country. The AGPL licence requires publishing changes to an exposed service.

## Alternatives
None named in the README.

## For you
Skip, since this is proxy administration, outside data and MLOps scope.
