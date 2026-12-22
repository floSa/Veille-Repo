# mbm110/MSN-GUARD

> An **Android VPN tunnel** with seven transports for filtered and difficult networks.

## The problem
On a restricted network, a single connection method eventually fails.

## What it actually does
The application owns the Android VPN and TUN and offers WireGuard, MASQUE, WoW, Psiphon, Tor, Foxy and SHARD, with MTU selection, verification that data actually gets through, fallback, profiles and split tunneling. Core in Rust.

## How it is wired
```mermaid
flowchart TD
  APP["app/src - VpnService"] --> CORE["core - noyau Rust"]
  APP --> LIBS["psiphon.aar"]
  APP --> REM["remote/policy.json"]
  CORE --> Q["core/quiche"]
  CORE --> A["core/aether"]
  APP --> ANY["anytls"]
```

## Trying it
No documented command: APKs from the releases; the build goes through GitHub Actions.

## Cost and gotchas
Free, Android 8 minimum. Some methods require an account or depend on remote relays and lists. Cryptocurrency donations requested.

## What it is not
It is not a circumvention guide nor an audited service. A project from August 2026, with connection parameters deliberately unpublished.

## Alternatives
None cited as a competitor in the README.

## For you
Skip it: a young, unaudited privacy tool, of no use for a data project.
