# ClusterM/wg-obfuscator

> WireGuard traffic obfuscator for networks that block this protocol through packet inspection.

## The problem
Some providers or states recognize and block WireGuard, which cuts off access to your own VPN.

## What it actually does
Placed at both ends, it scrambles UDP packets with a shared key, adds padding to handshakes and can mimic the STUN protocol. It handles several clients through an internal NAT table and runs on Linux, Windows, macOS, Docker, OpenWrt and MikroTik.

## How it is wired
```mermaid
flowchart TD
  CFG["config.c"] --> MAIN["wg-obfuscator.c"]
  MAIN --> OBF["obfuscation.c"]
  MAIN --> MASK["masking.c"]
  MASK --> STUN["masking_stun.c"]
  MAIN --> LOG["logging.c"]
  DOCK["Dockerfile"] --> MAIN
```

## Trying it
```bash
--source-lport=3333 --target=example.com:19999 --key=your_secret_key
```
The README documents options and configuration files; the installation part is not in the excerpt read.

## Cost and gotchas
Free, GPL-3.0. You need your own WireGuard server (a VPS, for example) and the tool on both sides. Watch out for routing loops with `AllowedIPs = 0.0.0.0/0`.

## What it is not
Neither a VPN nor strong encryption: the key serves to make the traffic unrecognizable. Unusable with a third-party commercial VPN. Legality depends on the country.

## Alternatives
None named in the README; WireGuard Obfuscator Easy is only a wrapper with a web interface.

## For you
Skip it for a data and MLOps profile: a very specific network need, only to be brought out if WireGuard is blocked.
