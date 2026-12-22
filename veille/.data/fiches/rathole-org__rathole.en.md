# rathole-org/rathole

> **Reverse proxy** in Rust for exposing a service behind a NAT through a public server.

## The problem
A machine behind a home router cannot be reached from the Internet.

## What it actually does
A public server and a client, configured in TOML, relay TCP or UDP with one token per service.
Optional Noise or TLS encryption, WebSocket transport possible.
Hot reload of the configuration.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.rs"] --> CFG["config.rs"]
  CW["config_watcher.rs"] --> CFG
  CFG --> SRV["server.rs"]
  CFG --> CLT["client.rs"]
  SRV --> PRO["protocol.rs"]
  CLT --> PRO
  PRO --> TR["transport/"]
```

## Trying it
```bash
./rathole server.toml
./rathole client.toml
```

## Cost and gotchas
You need a server with a public IP, at your expense. The default transport is unencrypted TCP: enable Noise or TLS.

## What it is not
Not a VPN.
The benchmark throughput gains, measured locally, do not always carry over to a real network.

## Alternatives
frp: very similar use and the reference for comparison.
ngrok: same service, cited by the README.

## For you
Keep an eye on it: a lightweight solution for exposing a local inference server, with encryption enabled.
