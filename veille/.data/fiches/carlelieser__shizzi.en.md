# carlelieser/shizzi

> **Android tethering over Wi-Fi or USB without root, thanks to Shizuku.**

## The problem
Tethering can be limited by the plan or coexist badly with a VPN.

## What it actually does
Creates a test TUN interface and designates it as the tethering upstream.
Forwards hotspot traffic through a Go module, over IPv4 and IPv6.
Is controlled by a quick tile, Tasker or MacroDroid.

## How it is wired
```mermaid
flowchart TD
  ma["MainActivity.kt"] --> vm["SessionViewModel.kt"]
  vm --> ss["SessionService.kt"]
  ss --> ts["TetherSession.kt"]
  ts --> tc["TetherClient.kt"]
  tc --> sg["ShizukuGate.kt"]
  ts --> dp["datapath/datapath.go"]
```

## Trying it
```bash
go install golang.org/x/mobile/cmd/gomobile@latest && gomobile init
./gradlew assembleDebug
```

## Cost and gotchas
Android 11 ARM64 and Shizuku 13.6.0; on Android 11 and 12, a module may be needed.
Bypassing the tethering quota may breach the carrier contract.

## What it is not
Not a VPN: it only lets yours through to the connected devices.
No license declared, so no reuse of the code.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a mobile network trick with an uncertain contractual framework, with no value for data or MLOps.
