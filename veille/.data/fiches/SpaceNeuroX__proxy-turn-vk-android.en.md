# SpaceNeuroX/proxy-turn-vk-android

> **Android VPN** to your own VPS through the TURN relay of VK calls.

## The problem
Some networks filter direct VPN connections.
The application makes the traffic look like the media stream of a WebRTC call.

## What it actually does
Creates a system VPN tunnel, encrypts the traffic, relays it through VK's TURN to a personal server.
Installs the server part on the VPS from the "Servers" tab.
`TunnelManager` launches the Go client, the Go server goes out to the Internet via WireGuard.
The project derives from WDTT, now archived, and evolves separately.

## How it is wired
```mermaid
flowchart TD
  A["MainActivity.kt"] --> D["servers/DeployManager.kt"]
  A --> E["tunnel/TunnelManager.kt"]
  E --> F["tunnel/RawTunVpnService.kt"]
  E --> H["go_client/main.go"]
  H --> K["server/main.go"]
  K --> L["server/wireguard.go"]
  D --> K
```

## Trying it
No command documented. The README describes: download the APK from Releases, add the VPS, create a profile, add the VK call hash.

## Cost and gotchas
A VPS at your expense and a VK call hash are needed.
Hijacking third-party infrastructure can be blocked at any time and breach VK's terms; documentation in Russian.

## What it is not
Not a turnkey VPN service nor a guarantee of anonymity.
Not the official successor of WDTT.

## Alternatives
None named as an alternative in the README; WDTT, its origin, is archived.

## For you
Skip: a mobile networking tool that depends on third-party infrastructure, outside the data and MLOps scope and legally uncertain.
