# logicog/RTLPlayground

> **Alternative firmware** for 2.5 Gbit switches with the RTL8372/8373 chip, for seasoned tinkerers.

## The problem
Cheap unmanaged switches hide hardware features, and the stock firmware of the managed versions remains limited.

## What it actually does
Written in C, it adds a web interface and serial console: VLAN, IGMP, link aggregation, mirroring, statistics, SFP information, web update. A simplified Spanning Tree is available; a simulator lets you test the interface on Linux.

## How it is wired
```mermaid
flowchart TD
  RP["rtlplayground.c"] --> MC["machine.c"]
  RP --> INIT["rtl837x_init.c"]
  INIT --> PORT["rtl837x_port.c"]
  PORT --> SFP["sfp.c"]
  RP --> UIP["uip/uip.c"]
  UIP --> HTTP["httpd/httpd.c"]
  HTTP --> APP["html/app.js"]
  RP --> CLI["cmd_parser.c"]
```

## Trying it
```bash
docker build -t rtlplayground-dev .
docker run --rm -v $(pwd):/workspace rtlplayground-dev make MACHINE=DEFAULT_8C_1SFP
```

## Cost and gotchas
Free, but plan on a SOIC-8 clip and a programmer to back up and recover. Opening the case voids the warranty. Default password `1234`, to be changed.

## What it is not
It is not a full replacement for a managed switch: no proprietary loop-prevention protocols and no DHCP. TLS and IPv6 are goals, not delivered features.

## Alternatives
None cited in the README.

## For you
Skip it unless you have a homelab with this exact hardware: the risk of bricking is real and the link with data is nil.
