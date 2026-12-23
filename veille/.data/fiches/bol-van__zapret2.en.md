# bol-van/zapret2

> **Packet manipulator** programmable in Lua against DPI, for routers and network insiders.

## The problem
Filtering by packet inspection blocks or throttles sites, and fixed countermeasures quickly stop working.
Changing a strategy in the old zapret required writing C.

## What it actually does
The C engine (nfqws2, winws2 on Windows) intercepts packets, recognizes the protocol and content type, then passes them to Lua functions.
Each function can let through, modify, split or drop the packet; the verdicts accumulate.
Profiles filter by port, protocol, host list and packet range.
Mainly targets OpenWrt; Linux, FreeBSD, OpenBSD and Windows too, not macOS.

## How it is wired
```mermaid
flowchart TD
  H["ipset/ listes d'hôtes"] --> F["nfq2/filter.c"]
  N["nfq2/nfqws.c"] --> F
  F --> D["nfq2/desync.c"]
  D --> L["nfq2/lua.c"]
  L --> LIB["lua/zapret-lib.lua"]
  LIB --> A["lua/zapret-antidpi.lua"]
  A --> B["files/fake"]
```

## Trying it
```bash
nfqws2 --qnum=200 --debug --lua-init=@zapret-lib.lua --lua-init=@zapret-antidpi.lua \
  --filter-tcp=80,443 --filter-l7=tls,http \
  --payload=tls_client_hello --lua-desync=fake:blob=fake_default_tls:tcp_md5:tls_mod=rnd,rndsni,dupsid \
  --payload=http_req --lua-desync=fake:blob=fake_default_http:tcp_md5
```
Assumes nftables rules that send the traffic to queue 200.

## Cost and gotchas
Free, root rights needed and networking knowledge required; the documentation is mostly in Russian.
No declared license. Going through Lua costs CPU if the interception filters are too broad.

## What it is not
Not a turnkey solution: the author says it is not intended for beginners.
Not a VPN or a remote service. The legality of circumvention depends on the country.

## Alternatives
- bol-van/zapret: the previous version, with strategies fixed in the C code.

## For you
Skip for a data or MLOps profile: a low-level network manipulation tool, with no license and unrelated to your job.
