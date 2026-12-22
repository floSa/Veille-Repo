# 233boy/v2ray

> A **script** to install and administer a V2Ray proxy server on Linux.

## The problem
Configuring V2Ray, the protocols and TLS by hand is long and error-prone.

## What it actually does
Installs the service and manages configurations through a `v2ray` command.
Supports VMess, VLESS, Trojan and Shadowsocks, with automatic TLS via Caddy.
Enables BBR, blocks BitTorrent and Chinese IPs.

## How it is wired
```mermaid
flowchart TD
  I["install.sh"] --> D["download.sh"]
  I --> S["systemd.sh"]
  M["v2ray.sh"] --> N["init.sh"]
  N --> C["core.sh"]
  C --> CA["caddy.sh"]
  C --> DN["dns.sh"]
```

## Trying it
```bash
v2ray help
v2ray add
v2ray status
```
Installation is deferred to the external tutorial.

## Cost and gotchas
A rented server at your expense. `del` deletes without confirmation. Proxy use is sometimes regulated depending on the country.

## What it is not
Not a VPN provider. Documentation in Chinese.
A script run as root: read it first.

## Alternatives
None named in the README.

## For you
Proxy infrastructure unrelated to data; useless without a need to get around network restrictions.
