# fujiapple852/trippy

> **Network diagnostic tool in Rust combining traceroute and ping in a terminal interface.**

## The problem
Ping and traceroute taken separately do not show where losses and latency appear over time.

## What it actually does
Sends repeated probes and displays the state of each hop in an interactive screen, or produces reports such as JSON. Runs on Linux, BSD, macOS and Windows.

## How it is wired
```mermaid
flowchart TD
  app["app.rs"] --> builder["builder.rs"]
  builder --> tracer["tracer.rs"]
  tracer --> strat["strategy.rs"]
  strat --> sock["net/socket.rs"]
  tracer --> state["state.rs"]
  state --> tui["tui_app.rs"]
  state --> json["report/json.rs"]
```

## Trying it
```bash
cargo install trippy --locked
sudo trip example.com
docker run -it fujiapple/trippy
```

## Cost and gotchas
Elevated rights needed by default; a guide explains how to do without them. The Windows firewall must let ICMP through.

## What it is not
Not continuous monitoring nor a packet analyzer.

## Alternatives
No alternative named in the README.

## For you
Useful to have at hand for debugging latency between services, with a JSON export to keep a record.
