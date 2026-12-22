# rekryt/iplist

> **Collection service** for IP addresses and CIDRs by domain, to configure routers and VPNs.

## The problem
The addresses behind a domain change, and IP-based routing rules quickly become outdated.

## What it actually does
An asynchronous PHP server that resolves the domains in the `config` files, queries `whois` and `ipcalc`, then serves the lists as JSON, text, Mikrotik, sing-box, Keenetic, PAC and others, with exclusions and custom templates.

## How it is wired
```mermaid
flowchart TD
  A["config JSON"] --> B["Site.php"]
  B --> C["DNSHelper.php"]
  C --> D["CIDRStorage.php"]
  D --> E["IPListService.php"]
  E --> F["MikrotikController.php"]
  E --> G["SingboxController.php"]
```

## Trying it
```bash
git clone https://github.com/rekryt/iplist.git
cd iplist
cp .env.example .env
docker compose up -d
```

## Cost and gotchas
Memory limited to 1024M by default, listens on all interfaces on port 8080: protect it. `sing-box` is required for the `srs` format. Documentation mostly in Russian.

## What it is not
Neither a VPN nor a firewall: it provides lists. Broad CIDRs may include services you did not target.

## Alternatives
None cited in the README.

## For you
Skip it: a network administration tool, unrelated to your data work except for home routing.
