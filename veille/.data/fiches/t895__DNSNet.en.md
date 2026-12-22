# t895/DNSNet

> **Blocker** of ads and malicious domains for Android, filtering DNS on the device.

## The problem
Blocking ads and harmful domains on Android without root or a remote server.

## What it actually does
Opens a local VPN service, reads each DNS query and blocks it according to host lists.
No traffic is sent to a remote VPN server.
Filtering core in Rust, Kotlin interface; successor to DNS66.

## How it is wired
```mermaid
flowchart TD
  APP["app"] --> UI["ui-app"]
  UI --> SET["settings"]
  SVC["service/src"] --> LIB["service/libnet"]
  LIB --> BIND["libnet_bindings"]
  SVC --> LOG["blocklogger"]
```

## Trying it
```bash
rustup target add x86_64-linux-android aarch64-linux-android armv7-linux-androideabi
./gradlew assembleDebug
```

## Cost and gotchas
Free; occupies Android's single VPN slot and uses a little battery. Building on Windows is broken.

## What it is not
Not an anonymising VPN.
Domain-name filtering does not block everything.

## Alternatives
- AdAway: with root, less resource-hungry.
- DNS66: the original application.

## For you
Skip for your job; it is a personal tool for your phone.
