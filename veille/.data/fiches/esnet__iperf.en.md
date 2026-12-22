# esnet/iperf

> **TCP, UDP and SCTP bandwidth measurement between two machines, by ESnet.**

## The problem
When a transfer is slow, you don't know whether it is the network, the disk or the application.
You need to measure the maximum achievable throughput.

## What it actually does
A server and a client exchange traffic, then report throughput, loss and other parameters.
Optional JSON output, zero-copy mode, CPU affinity.
Also available as a library (`libiperf`).

## How it is wired
```mermaid
flowchart TD
  CLI["src/main.c"] --> API["iperf_api.c"]
  API --> C["iperf_client_api.c"]
  API --> S["iperf_server_api.c"]
  API --> TCP["iperf_tcp.c"]
  API --> UDP["iperf_udp.c"]
  API --> JSON["cjson.c"]
  API --> AUTH["iperf_auth.c"]
```

## Trying it
```bash
git clone https://github.com/esnet/iperf.git
./configure; make; make install
```

## Cost and gotchas
Saturates the link under test: run it outside peak hours.
Only Ubuntu, FreeBSD and macOS are officially supported; a three-clause BSD licence is announced.

## What it is not
Not compatible with iperf 2.
Not a continuous monitoring tool.

## Alternatives
No repository cited; iperf2, nuttcp and netperf are mentioned as neighbouring tools.

## For you
Adopt it to diagnose slow transfers between storage and compute nodes: JSON output that is easy to archive.
