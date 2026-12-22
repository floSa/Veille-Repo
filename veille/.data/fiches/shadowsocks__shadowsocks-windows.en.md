# shadowsocks/shadowsocks-windows

> **The Windows client for the Shadowsocks encrypted proxy, with PAC rules and global mode.**

## The problem
Sending Windows applications through a Shadowsocks server requires a local client.
Choosing which sites go through the tunnel requires rules to maintain.

## What it actually does
A taskbar menu manages the servers and the system proxy.
A local listener receives SOCKS or HTTP traffic, which a relay encrypts and sends to the server.
PAC rules are generated from the geosite database, with user rules, automatic server switching, UDP and plugins.

## How it is wired
```mermaid
flowchart TD
  M["MenuViewController.cs"] --> C["ShadowsocksController.cs"]
  C --> L["Listener.cs"]
  L --> T["TCPRelay.cs"]
  L --> U["UDPRelay.cs"]
  T --> E["AEADEncryptor.cs"]
  C --> P["PACDaemon.cs"]
```

## Trying it
No installation command: download the release.
```bash
netsh winhttp import proxy source=ie
```

## Cost and gotchas
You need a Shadowsocks server, plus .NET Framework 4.8 and the Visual C++ 2015 (x86) redistributable.
Use may be regulated by law or network policy.

## What it is not
Not a full VPN: for UDP, you need a tool such as SocksCap or ProxyCap.
No server is provided. The last push dates from January 2025.

## Alternatives
- SwitchyOmega: cited for managing multiple instances, as a complement rather than a replacement.

## For you
Skip: a Windows network tool unrelated to data or MLOps, and not very active.
