# netchx/netch

> **Proxy client for Windows** redirecting process or system traffic to a server.

## The problem
Many programs, including games, offer no proxy setting.

## What it actually does
Intercepts traffic per process (Netfilter driver), through a virtual adapter (WinTUN), in network sharing or as a web proxy.
Handles Socks5, Shadowsocks, WireGuard, Trojan, VMess and VLESS.
The interface drives a controller that launches the protocol core suited to the mode.

## How it is wired
```mermaid
flowchart TD
  UI["Netch.App/MainWindow.xaml"] --> MC["MainController.cs"]
  MC --> MS["ModeService.cs"]
  MS --> MD["Storage/mode-v2"]
  MC --> SRV["Servers"]
  MC --> NF["NFController.cs"]
  NF --> RD["Redirector.cpp"]
  MC --> TC["TUNController.cs"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need your own or a rented proxy server, and Windows with .NET 6. Network drivers are installed at system level.

## What it is not
Not a VPN service: no server is provided.
The repository announces the removal of the 1.0 releases and code in view of a 2.0.

## Alternatives
No alternative named in the README.

## For you
Skip it, since it is limited to Windows, in transition to a rewrite and foreign to data and MLOps.
