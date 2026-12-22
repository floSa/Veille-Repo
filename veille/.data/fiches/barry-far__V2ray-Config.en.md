# barry-far/V2ray-Config

> **Public lists** of free V2ray configurations, to import into a proxy client.

## The problem
Without your own server, it is hard to find exit points to get around filtering.

## What it actually does
Scripts collect and sort links, published as subscription files.
Sorted by protocol: VMess, VLESS, Trojan, Shadowsocks, ShadowSocksR.
Updates announced every 15 minutes.

## How it is wired
```mermaid
flowchart TD
  A["Files/app.py"] --> S["Files/sort.py"]
  S --> SUB["Sub1.txt à Sub8.txt et suivants"]
  SUB --> ALL["All_Configs_Sub.txt"]
  ALL --> B64["version base64"]
  S --> P["Splitted-By-Protocol"]
```

## Trying it
No documented command. Copy a subscription URL into a client such as Hiddify or v2rayNG.

## Cost and gotchas
Free, but the servers are run by strangers who can observe the traffic.

## What it is not
It is not a reliable service nor a guarantee of anonymity, despite the README's promise.
Legality depends on the country.

## Alternatives
None named in the README.

## For you
Skip, since routing data through anonymous proxies is an unacceptable risk.
