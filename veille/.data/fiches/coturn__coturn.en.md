# coturn/coturn

> Free **TURN and STUN server** for relaying VoIP and WebRTC streams through NATs.

## The problem
Two clients behind NATs often cannot reach each other directly.

## What it actually does
Relays over UDP, TCP, TLS and DTLS, with long-term or temporary-secret authentication.
SQLite, PostgreSQL, MySQL, Redis or MongoDB user databases.
Prometheus metrics and an administration interface.

## How it is wired
```mermaid
flowchart TD
  MR["mainrelay.c"] --> NE["netengine.c"]
  NE --> TS["ns_turn_server.c"]
  TS --> AL["ns_turn_allocation.c"]
  TS --> DB["dbdrivers"]
  MR --> PR["prom.c"]
  MR --> AD["turn_admin_server.c"]
```

## Trying it
```bash
apt install coturn
turnserver --log-file stdout
```

## Cost and gotchas
Free; the relayed bandwidth is on you. Docker exposes a wide range of UDP ports. Prometheus is absent from the apt package. Configure authentication before exposing it.

## What it is not
Not a signalling or conferencing server.
Some of the RFC 8489 authentication additions are not implemented.

## Alternatives
None named in the README.

## For you
Watch: a building block needed only if you deploy a real-time audio or video application.
