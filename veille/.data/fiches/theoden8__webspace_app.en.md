# theoden8/webspace_app

> **Application that organizes websites and web apps into isolated spaces, on mobile and macOS.**

## The problem
Accounts and cookies from several sites get mixed up in a browser.
Trackers and ads follow you from one site to another.

## What it actually does
Flutter browser with cookies and language isolated per site.
Ad and domain blocking, stripping of tracking parameters, proxy and user scripts.
Import and export of settings.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> CTRL["lib/controllers"]
  CTRL --> SERV["lib/services"]
  SERV --> JS["lib/js"]
  SERV --> AND["android/app"]
  SERV --> LIN["linux/egress_relay.cc"]
  LIN --> TOR["go/iptproxy"]
  TEST["test"] --> SERV
```

## Trying it
```bash
git clone https://github.com/theoden8/webspace_app
cd webspace_app
fvm install
fvm flutter pub get
./scripts/build_rust.sh linux
```

## Cost and gotchas
Free, distributed on the mobile and macOS stores. Without `cargo`, the build succeeds but content blocking is inactive, and Windows ships without the library.

## What it is not
It is not a general-purpose browser.
The macOS build from CI is ad hoc signed: secure storage does not work in it.

## Alternatives
None cited in the README.

## For you
Skip for work: personal browsing comfort, unrelated to data or MLOps.
