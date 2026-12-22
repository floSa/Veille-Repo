# PhoenixNil/XrayUI-dev

> Graphical **Windows client** for the Xray core, aimed at proxy users.

## The problem
The Xray core is configured through files, which is painful by hand.
Managing subscriptions and routing rules calls for an interface.

## What it actually does
It handles Shadowsocks, VMess, VLESS, Trojan, Hysteria2, WireGuard and proxy chains.
It offers TUN mode, subscription import, geoip/geosite rules and auto-start.
A small Rust program takes care of updates.

## How it is wired
```mermaid
flowchart TD
  MW["MainWindow.xaml"] --> VMD["MainViewModel.cs"]
  VMD --> SUB["SubscriptionParser.cs"]
  SUB --> NL["NodeLinkParser.cs"]
  VMD --> XS["XrayService.cs"]
  XS --> CB["XrayConfigBuilder.cs"]
  VMD --> TUN["TunService.cs"]
```

## Trying it
```powershell
dotnet build -c Release -p:Platform=x64
dotnet publish -c Release -r win-x64 -p:Platform=x64
```

## Cost and gotchas
Windows 10 1809 or later; compiling requires Visual Studio and, to publish, Rust.
You must supply your own servers.

## What it is not
It is not a VPN service: no server is provided.
The legality of its use depends on the country.

## Alternatives
No alternative named in the README.

## For you
Skip: a desktop proxy client, with no role in data or MLOps work.
