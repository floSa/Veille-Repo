# elastic/hipio

> **Wildcard DNS server** that resolves any name containing an IP address to that address.

## The problem
Testing services with various hostnames forces you to manage DNS entries.

## What it actually does
`anything.IP.domain` returns the IP written in the name.
Standalone, without PowerDNS, with configurable A, NS and SOA records.
Logs every query as JSON lines.

## How it is wired
```mermaid
flowchart TD
M["app/Main.hs"] --> L["src/Lib.hs"]
L --> P["src/Parse.hs"]
T["test/ParseSpec.hs"] --> P
CB["hipio.cabal"] --> M
S["stack.yaml"] --> CB
```

## Trying it
```bash
hipio DOMAIN [PORT] [-a RECORD] [--ns RECORD] --soa-email EMAIL
```

## Cost and gotchas
A Haskell toolchain to compile; you need to delegate a domain and open port 53.
Archived since its last push in February 2025.

## What it is not
Not a general-purpose DNS server.
No longer maintained.

## Alternatives
- xip.io and nip.io: equivalent hosted services, with nothing to operate.

## For you
Skip it: archived repository, and nip.io covers the need without a server.
