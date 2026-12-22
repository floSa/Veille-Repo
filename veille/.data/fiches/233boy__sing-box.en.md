# 233boy/sing-box

> **An install and management script** for the sing-box proxy, for those who run their own server.

## The problem
Configuring sing-box by hand, protocol by protocol, with TLS and a system service, is tedious.

## What it actually does
Installs the binary and the systemd service, then adds, changes, shows or deletes configurations (VLESS-REALITY by default, TUIC, Trojan, Hysteria2, Shadowsocks 2022, VMess). Several configurations run together, with automatic TLS via Caddy and BBR activation.

## How it is wired
```mermaid
flowchart TD
  inst["install.sh"] --> dl["src/download.sh"]
  inst --> sysd["src/systemd.sh"]
  cmd["sing-box.sh"] --> core["src/core.sh"]
  core --> caddy["src/caddy.sh"]
  core --> dns["src/dns.sh"]
  cmd --> bbr["src/bbr.sh"]
```

## Trying it
```bash
sing-box help
sing-box add
sing-box info
```
The install command is not in the README; it points to the online documentation.

## Cost and gotchas
Free, but you need a server at your own expense and sometimes a domain. `del` and `ddel` delete without confirmation.

## What it is not
Not sing-box itself: it is a shell wrapper. Documentation in Chinese. Check the legality of proxies in your country.

## Alternatives
None named in the README.

## For you
Skip it: outside data and AI, and a third-party script run as root needs review before any use.
