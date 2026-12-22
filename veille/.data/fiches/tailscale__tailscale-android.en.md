# tailscale/tailscale-android

> **Tailscale's Android client to join a WireGuard private network from your phone.**

## The problem
Reaching your machines remotely means opening ports or managing a VPN.
Configuring WireGuard by hand is tedious.

## What it actually does
A Kotlin Compose interface drives a Go backend compiled with gomobile.
An Android service creates the VPN tunnel and receives state changes.
Fleet management (MDM) settings are supported.

## How it is wired
```mermaid
flowchart TD
  ma["MainActivity.kt"] --> mv["MainView.kt"]
  mv --> vm["MainViewModel.kt"]
  vm --> la["localapi/Client.kt"]
  la --> lapi["libtailscale/localapi.go"]
  ma --> ipn["IPNService.kt"]
  ipn --> vb["VPNServiceBuilder.kt"]
  vb --> net["libtailscale/net.go"]
```

## Trying it
```bash
make docker-shell
make apk
make install
```

## Cost and gotchas
The app depends on the Tailscale service and an account; pricing is not given in the README.
Building requires Go and the Android SDK; the F-Droid APKs are not verified by the publisher.

## What it is not
It is not a consumer privacy VPN.
This repository does not contain the hosted service.

## Alternatives
No alternative named in the README.

## For you
Adopt from the Play Store to reach your GPU machine or notebooks remotely; building the repository is not necessary.
