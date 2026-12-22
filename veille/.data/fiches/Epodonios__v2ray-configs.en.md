# Epodonios/v2ray-configs

> **Lists of free V2Ray proxy configurations, updated automatically.**

## The problem
Finding a working proxy server in a filtered network takes time.

## What it actually does
The repository publishes subscription links, global, in Base64 or by protocol (VMess, VLess, Trojan, Shadowsocks).
Bundles of 250 configurations are offered.
The README also touts MEMENTO, a Windows configuration manager, and a latency test script.

## How it is wired
Diagram simplified from the note, no diagram provided.
```mermaid
flowchart TD
  MAJ["Mise à jour automatique"] --> ALL["All_Configs_Sub.txt"]
  MAJ --> SPLIT["Splitted-By-Protocol"]
  ALL --> CLIENT["Client V2Ray"]
  SPLIT --> CLIENT
  CLIENT --> SRV["Serveurs tiers"]
```

## Trying it
No documented command: paste a subscription link into a client such as v2rayNG.

## Cost and gotchas
Free, but the servers are of unknown origin and can observe traffic.
Use may be restricted by law or company policy.

## What it is not
Not a trustworthy VPN or a service with guaranteed anonymity, despite the README's promises.

## Alternatives
No alternative repository named; v2rayNG, Hiddify Next and v2rayN are clients.

## For you
Skip it and above all do not connect it on a work machine, because the servers cannot be verified.
