# vpnhood/VpnHood

> **VPN in C#**, client and server, designed against network filtering, for individuals and developers.

## The problem
Firewalls with deep inspection block common VPN protocols.

## What it actually does
Windows, Android, iOS and Linux clients; Windows or Linux server without administrator rights or network configuration.
UDP, TCP, QUIC and camouflaged protocols, proxy relays, selective routing per application or country.
NuGet libraries and a billing and advertising interface for building your own application.

## How it is wired
```mermaid
flowchart TD
  SLN["VpnHood.slnx"] --> APP["src/apps"]
  APP --> LIB["src/libs"]
  TST["tests/VpnHood.Test"] --> LIB
  TAPP["AppLogic.Test"] --> APP
  PUB["pub/ Publish.ps1"] --> APP
  DOC["docs"] --> PUB
```

## Trying it
No command documented in the README; the clients are downloaded from the "Get VpnHood" section and the documentation details the rest.

## Cost and gotchas
LGPL-2.1 code. Hosting your server is at your expense; advertising and payment integrations exist for publishers.
Check the legality of circumvention in your country.

## What it is not
Not guaranteed anonymity: a provider can still block it (the README addresses the question).
The free tier of the public application is not described here.

## Alternatives
None named in the README.

## For you
Worth following if you need a self-hosted tunnel behind a restrictive network; the Open Tech Fund audit is a point in its favour.
