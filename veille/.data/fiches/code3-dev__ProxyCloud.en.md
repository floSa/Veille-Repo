# code3-dev/ProxyCloud

> V2Ray and MTProto VPN and proxy **client** in Flutter, to get around network restrictions.

## The problem
Using V2Ray servers or Telegram proxies requires a client able to manage subscriptions.

## What it actually does
Imports subscriptions, tests ping, picks a server and starts the Xray tunnel.
Per-app tunnel, custom DNS, MTProto proxies for Telegram.
Android, Windows, macOS and Linux.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> SCR["screens"]
  SCR --> PROV["v2ray_provider.dart"]
  PROV --> SVC["v2ray_service"]
  SVC --> DART["flutter_v2ray.dart"]
  DART --> URL["lib/url"]
  DART --> JAVA["V2rayVPNService.java"]
```

## Trying it
```bash
git clone https://github.com/code3-dev/ProxyCloud.git
cd ProxyCloud
flutter pub get
flutter run
```

## Cost and gotchas
Free, but the servers come from third parties whose reliability nothing guarantees: your traffic goes through them. Legality depends on the country.

## What it is not
Not a guaranteed VPN provider: the security claims in the README are unsupported.
No audit announced.

## Alternatives
Not documented in the README.

## For you
Skip: routing professional data through unknown servers is a risk with no benefit for your work.
