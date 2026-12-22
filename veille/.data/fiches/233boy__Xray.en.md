# 233boy/Xray

> **A script to install and manage an Xray proxy server, for VPS administrators.**

## The problem
Configuring Xray by hand, with TLS and several protocols, is tedious.
Errors in JSON files are frequent.

## What it actually does
A script installs the core and the `xray` command.
It adds, modifies and deletes multiple configurations (VLESS-REALITY by default, Trojan, VMess, Shadowsocks).
It manages systemd, Caddy, DNS and BBR.

## How it is wired
```mermaid
flowchart TD
  ins["install.sh"] --> dl["src/download.sh"]
  ins --> init["src/init.sh"]
  init --> xr["xray.sh"]
  xr --> core["src/core.sh"]
  core --> caddy["src/caddy.sh"]
  xr --> sd["src/systemd.sh"]
```

## Trying it
```bash
xray help
```
The install command is on an external site.

## Cost and gotchas
You need a server at your own expense; `del` deletes without confirmation.
Using a proxy may be restricted by law or by the hosting provider.

## What it is not
It is not the Xray core.
It is not a turnkey VPN; the documentation is in Chinese.

## Alternatives
No alternative named in the README.

## For you
Skip it: personal proxy administration, outside data / AI, with a script run as root from an external source that needs auditing.
