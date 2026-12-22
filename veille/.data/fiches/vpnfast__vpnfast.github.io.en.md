# vpnfast/vpnfast.github.io

> **Article in Chinese** ranking VPNs and censorship-circumvention services.

## The problem
Users in China struggle to know which VPN still works.

## What it actually does
A Jekyll page published on GitHub Pages presents a ranking (Starfirewall first, then StrongVPN, ExpressVPN, PureVPN, PrivateVPN, NordVPN), with prices, tutorials and advice on nodes.
There is no software.

## How it is wired
```mermaid
flowchart TD
  CF["_config.yml"] --> LY["default.html"]
  IX["index.md"] --> LY
  RD["README.md"] --> IX
  LY --> PU["GitHub Pages"]
  GG["fichier de vérification Google"] --> PU
```

## Trying it
No command documented.

## Cost and gotchas
Reading is free, but the recommended services are paid.
The speed measurements come from the author with no verifiable protocol.

## What it is not
It is not an independent comparison: the promotional tone, the discount offers and the emphasis on one service suggest affiliate content.
It is not a tool.

## Alternatives
Undocumented: no repository named.

## For you
Skip, because it is a commercial article with no code or measurement method, unrelated to data.
