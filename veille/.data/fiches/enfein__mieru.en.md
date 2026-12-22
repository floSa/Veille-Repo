# enfein/mieru

> **Encrypted proxy**, client and server, designed to resist detection by China's Great Firewall.

## The problem
Common proxies are spotted by traffic analysis or active probing.

## What it actually does
Two binaries: `mieru` on the client side, `mita` on the server side, with SOCKS5, HTTP and HTTPS interfaces.
XChaCha20-Poly1305 encryption, random padding and replay detection.
No TLS or domain name, several users per server.

## How it is wired
```mermaid
flowchart TD
  C["cmd/mieru"] --> CTL["pkg/appctl"]
  S["cmd/mita"] --> CTL
  CTL --> SK["pkg/socks5"]
  CTL --> SES["pkg/protocol session et mux"]
  SES --> UN["underlay TCP et UDP"]
  UN --> CI["pkg/cipher"]
  UN --> RP["pkg/replay"]
```

## Trying it
No command in the README, which points to the server and client installation guides.

## Cost and gotchas
You need to rent a server outside the filtered area. Keys depend on system time: clocks must be synchronised.

## What it is not
It is neither a full VPN nor a guarantee of anonymity. GPL-3.0 licence.

## Alternatives
- mihomo: compatible third-party server software.
- enfein/mbox: derived from sing-box, server side.

## For you
Skip, since this is network censorship circumvention, outside the data and AI scope.
