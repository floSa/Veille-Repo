# hotyue/IP-Sentinel

> **Shell and Python agents** that simulate local browsing to correct a VPS's geolocation.

## The problem
Databases such as Google's sometimes place a server IP in the wrong country.
This restricts services depending on the region.

## What it actually does
Each VPS periodically runs modules (Google, trust, quality) fed by `data/map.json` and regional keywords.
The agents report to a master Telegram bot, with a SQLite database, which can drive them remotely and update them.
Requests are signed with HMAC.

## How it is wired
```mermaid
flowchart TD
  I["install.sh"] --> D["core/agent_daemon.sh"]
  D --> R["core/runner.sh"]
  M["data/map.json"] --> R
  R --> G["core/mod_google.sh"]
  R --> T["core/tg_report.sh"]
  T --> B["master/tg_master.sh"]
```

## Trying it
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/master/install_master.sh)"
bash -c "$(curl -fsSL https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/install.sh)"
```

## Cost and gotchas
You need VPSs and a Telegram bot; the installation runs a remote script and touches the firewall.
Public mode entrusts control to the author's bot, and a `telemetry/` folder counts installations.

## What it is not
It is not a VPN and the effect on geolocation is not guaranteed.
The simulated traffic may breach the terms of the targeted services, which the README acknowledges in a warning.

## Alternatives
None named in the README.

## For you
Ignore: running a remote script with remote control on your servers is a risk with no benefit for data use.
