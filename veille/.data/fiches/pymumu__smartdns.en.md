# pymumu/smartdns

> **Local DNS server** that returns the fastest address among several resolvers.

## The problem
A single resolver can give a distant, slow address, or go down.

## What it actually does
Queries several upstream servers in parallel, measures the addresses received and returns the fastest.
Handles UDP, TCP, DOT, DOH, DOQ and DOH3, with caching.
Supports per-domain and per-client rules, and ad blocking.
Runs on Linux, OpenWrt, Asus routers and Windows.

## How it is wired
```mermaid
flowchart TD
  conf["smartdns.conf"] --> dc["dns_conf/dns_conf.c"]
  dc --> server["dns_server/dns_server.c"]
  server --> cache["dns_cache.c"]
  server --> client["dns_client/dns_client.c"]
  server --> speed["dns_server/speed_check.c"]
  speed --> ping["fast_ping/fast_ping.c"]
```

## Trying it
No install command in the README. It cites the script `package/build-pkg.sh` and the site pymumu.github.io/smartdns.

## Cost and gotchas
Free, GPL-3.0. README in Chinese despite the "English" link.
Becoming the network's DNS makes it a single point of failure.

## What it is not
Not a VPN or a proxy: only name resolution is concerned.
The speed gain shown is an example, not a guarantee.

## Alternatives
- DNSmasq: its all-servers mode is the README's comparison; SmartDNS picks the fastest address.

## For you
Skip: a home network or router tool, with no value for data, AI or MLOps work.
