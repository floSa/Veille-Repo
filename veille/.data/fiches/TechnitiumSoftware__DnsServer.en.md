# TechnitiumSoftware/DnsServer

> **Self-hosted DNS server, authoritative and recursive**, with a web console and domain blocking.

## The problem
The provider's DNS sees the sites visited and can redirect; nothing filters the whole network.

## What it actually does
Resolves and hosts zones, encrypts via DoT, DoH and DoQ, blocks by lists, validates DNSSEC.
Adds DHCP, clustering, OIDC SSO, an HTTP API and loadable applications for custom responses.

## How it is wired
```mermaid
flowchart TD
  APP["DnsServerApp/Program.cs"] --> WEB["DnsWebService.cs"]
  WEB --> DNS["Dns/DnsServer.cs"]
  WEB --> AUTH["AuthManager.cs"]
  WEB --> DHCP["DhcpServer.cs"]
  DNS --> CACHE["CacheZoneManager.cs"]
  DNS --> APPM["DnsApplicationManager.cs"]
```

## Trying it
No command in the README: Windows installer, .NET 10 portable application, Docker Hub image with `docker-compose.yml`.

## Cost and gotchas
Free. It becomes the single point of resolution: a failure cuts off the network.
Do not expose it as an open resolver on the Internet.

## What it is not
It is not a VPN: it does not hide your IP address.
GPL-3.0 constrains modified redistributions.

## Alternatives
No alternative named in the README.

## For you
Worth watching: handy for an MLOps homelab that wants internal names and an API, with no direct link to models.
