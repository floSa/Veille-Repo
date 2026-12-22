# heiher/hev-socks5-tunnel

> Lightweight tun2socks **tunnel** in C that routes IP traffic through a Socks5 proxy.

## The problem
Many programs ignore proxy settings.
Their traffic then has to be captured at the network level.

## What it actually does
Creates a TUN interface and converts IPv4 and IPv6 packets into TCP or UDP sessions to a Socks5 server.
Handles UDP, an optional mapped DNS and a YAML configuration.
Runs on Linux, Android, FreeBSD, macOS, iOS and Windows, also as a library or Docker image.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/hev-main.c"] --> CFG["hev-config.c"]
  MAIN --> TUN["hev-socks5-tunnel.c"]
  TUN --> LIN["hev-tunnel-linux.c"]
  TUN --> SES["hev-socks5-session.c"]
  SES --> TCP["session-tcp.c"]
  SES --> UDP["session-udp.c"]
```

## Trying it
```bash
git clone --recursive https://github.com/heiher/hev-socks5-tunnel
cd hev-socks5-tunnel
make
bin/hev-socks5-tunnel conf/main.yml
```

## Cost and gotchas
Free, but you need a Socks5 server. Network privileges and routes to configure by hand.
A badly set route cuts the connection or loops back to the proxy.

## What it is not
Neither a proxy server nor an end-to-end encrypting VPN.
On Windows, no daemon mode and `wintun.dll` required.

## Alternatives
None named in the README.

## For you
Ignore unless you have a precise need to force a container's or machine's traffic into a proxy: this is network plumbing.
