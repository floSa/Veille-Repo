# the-tcpdump-group/libpcap

> Portable C library for packet capture, for network and monitoring tools.

## The problem
Each system exposes its own capture interface, which forces rewriting this code per platform.

## What it actually does
It offers a single API to capture packets in user space.
Text filters are compiled into BPF and then evaluated by the library or the kernel.
It reads and writes pcap and pcapng capture files.
Remote capture goes through rpcapd.

## How it is wired
```mermaid
flowchart TD
  pc["pcap.c"] --> lin["pcap-linux.c"]
  pc --> bpf["pcap-bpf.c"]
  sc["scanner.l"] --> gr["grammar.y.in"]
  gr --> gen["gencode.c"]
  gen --> opt["optimize.c"]
  pc --> sv["savefile.c"]
```

## Trying it
No build command in the README, which refers to the documentation folder.

## Cost and gotchas
Free; capture usually requires elevated privileges, and the license is to be checked in the repository.

## What it is not
Not a protocol analyzer nor a graphical interface.
It is a low-level layer in C.

## Alternatives
None named in the README.

## For you
Worth watching as a well-known foundation: useful if you build traffic collection for anomaly detection, useless otherwise.
