# DanielLavrushin/b4

> Linux **service** that circumvents deep packet inspection blocking, for routers, servers and workstations.

## The problem
Some providers block sites by inspecting traffic (DPI), with no simple solution for a whole network.

## What it actually does
Rewrites packets via NFQUEUE (fragmentation, fake packets) so that DPI does not classify the connection. "Sets" associate domains or IPs with strategies, DNS and routing. Automatic discovery tests the strategies, and the web interface listens on port 7000.

## How it is wired
```mermaid
flowchart TD
  UI["hub/ui"] --> HT["src/http"]
  HT --> CF["src/config"]
  DV["src/discovery"] --> CF
  CF --> NF["src/nfq"]
  TB["src/tables"] --> NF
  IM["installer/main.sh"] --> IP["installer/platforms"]
```

## Trying it
```bash
docker run -d --name b4 --network host \
  --cap-add NET_ADMIN --cap-add NET_RAW --cap-add SYS_MODULE \
  -v /etc/b4:/etc/b4 \
  lavrushin/b4:latest
```

## Cost and gotchas
Requires root and a Linux host with `--network host`. The interface and API have no authentication until a username and password are set.

## What it is not
Neither a VPN nor an anonymity tool. Devices' own DoH bypasses its DNS handling, and legality depends on the country.

## Alternatives
zapret: the DPI techniques B4 draws on.
byedpi: proxy-based circumvention.
GoodbyeDPI: for Windows.

## For you
Skip it: an anti-censorship network tool, of no data or MLOps use, and one that asks for broad root privileges.
