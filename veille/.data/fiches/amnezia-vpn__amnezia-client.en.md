# amnezia-vpn/amnezia-client

> **VPN client** that installs and controls your own server, with obfuscated-traffic protocols.

## The problem
Setting up a personal VPN means configuring server, containers and clients by hand.

## What it actually does
You give an IP, SSH username and password: it installs Docker containers on the server.
It handles OpenVPN, WireGuard, IKEv2, AmneziaWG, XRay and Shadowsocks.
Split tunnelling selects sites or applications, and a paid subscription exists.

## How it is wired
```mermaid
flowchart TD
  UI["installUiController.cpp"] --> IC["installController.cpp"]
  IC --> SSH["sshSession.cpp"]
  SSH --> SRV["Serveur utilisateur"]
  CC["connectionController.cpp"] --> CFG["containerConfig.h"]
  CC --> AWG["awgProtocol.cpp"]
  CC --> XR["xrayProtocol.cpp"]
```

## Trying it
```bash
git submodule update --init --recursive
deploy/build.sh
```

## Cost and gotchas
You need your own server, paid separately, or the Premium offer.
Building requires CMake, Qt 6.10 or later and Conan. Handing over a root SSH password calls for caution.

## What it is not
Not a provider of free servers.
The VPN does not ensure anonymity on its own.

## Alternatives
No alternative named in the README.

## For you
Watch: useful for securing access to a remote machine, with no role in a data pipeline.
