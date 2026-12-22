# cbeuw/Cloak

> Pluggable transport that makes proxy traffic look like web browsing, against censorship.

## The problem
Tools such as OpenVPN have clear network fingerprints, easy for a censor to filter.

## What it actually does
Sits in front of Shadowsocks, OpenVPN or Tor; the server looks like an ordinary website, including under probing.
Multiplexes over several TCP connections, handles several users with quotas.
Can go through a CDN.

## How it is wired
```mermaid
flowchart TD
  C1["ck-client.go"] --> C3["client/auth.go"]
  C3 --> M1["multiplex/session.go"]
  M1 --> M3["switchboard.go"]
  S1["ck-server.go"] --> S2["dispatcher.go"]
  M3 --> S2
  S2 --> S4["usermanager"]
```

## Trying it
```bash
git clone https://github.com/cbeuw/Cloak
cd Cloak
go get ./...
make
```

## Cost and gotchas
Free, GPL-3.0. You need your own server and an underlying proxy; only leave encryption at `plain` if that proxy already encrypts and authenticates.

## What it is not
Not a standalone proxy.
Not a guarantee of transport security, the encryption mainly aims to hide fingerprints.

## Alternatives
GoQuiet is cited as comparable behavior, with no repository given.

## For you
Skip: anti-censorship networking, useful for a specific personal need, not for data.
