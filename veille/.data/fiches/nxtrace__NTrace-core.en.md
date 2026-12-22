# nxtrace/NTrace-core

> **Traceroute and MTR tool in Go that geolocates each hop, in the terminal or on the web.**

## The problem
Traceroute gives raw addresses: you see neither where traffic goes nor at which operator it degrades.

## What it actually does
Probes over ICMP, TCP or UDP, in IPv4 and IPv6, annotates hops with their geolocation, offers an MTR mode, JSON and raw outputs, a web interface with MCP and a `--doctor` diagnostic. Three binary variants.

## How it is wired
```mermaid
flowchart TD
  main["main.go"] --> cmd["cmd/"]
  cmd --> trace["trace/trace.go"]
  trace --> sock["trace/internal"]
  trace --> geo["ipgeo/ipgeo.go"]
  trace --> print["printer/"]
  cmd --> server["server/server.go"]
  trace --> rep["reporter/reporter.go"]
```

## Trying it
```bash
brew install nexttrace
nexttrace 1.0.0.1
nexttrace --tcp --port 443 2001:4860:4860::8888
nexttrace --doctor example.com
```

## Cost and gotchas
Geolocation calls external APIs. On Windows, TCP and UDP require administrator rights and WinDivert, support announced as experimental. GPL-3.0.

## What it is not
Not a continuous network monitor. The default mode will switch to MTR, not before 2027: force `--traceroute` in scripts.

## Alternatives
No alternative named in the README.

## For you
Useful for diagnosing latency to an endpoint or remote storage, with usable JSON output.
