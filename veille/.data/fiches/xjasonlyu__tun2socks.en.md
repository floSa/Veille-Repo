# xjasonlyu/tun2socks

> **Redirects all traffic** from a TUN interface to a proxy, on Linux, macOS, Windows and BSD.

## The problem
Many applications ignore proxy settings; it is impossible to force them through one by one.

## What it actually does
Opens a TUN device, reassembles TCP and UDP flows with the gVisor stack, then sends them to an HTTP, SOCKS, Shadowsocks, SSH or relay proxy. Can act as a layer 3 gateway for other machines; IPv6 supported.

## How it is wired
```mermaid
flowchart TD
  main["main.go"] --> eng["engine/engine.go"]
  eng --> tun["device/tun/tun.go"]
  tun --> stack["stack.go"]
  stack --> tunnel["tunnel/tunnel.go"]
  tunnel --> proxy["proxy/proxy.go"]
  eng --> api["restapi/server.go"]
```

## Trying it
No command in the README; installation and quick start are on the wiki.

## Cost and gotchas
Free; you need an existing proxy and the rights to create the interface and change routing.

## What it is not
Not a proxy or an encrypting VPN by itself. The performance claim "in all scenarios" needs checking.

## Alternatives
None named as a substitute in the README.

## For you
Keep an eye on it: handy for getting a stubborn job or container out through a corporate proxy.
