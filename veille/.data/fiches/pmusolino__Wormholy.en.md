# pmusolino/Wormholy

> **Embedded network inspector** for iOS apps, opened by shaking the device.

## The problem
Seeing an iOS app's HTTPS requests requires a proxy and certificates.
It slows down debugging.

## What it actually does
It activates on load, with no import, by adding a `URLProtocol` to `URLSession` sessions.
It records requests and responses, filters them, computes statistics.
Export as a Postman collection or as cURL.

## How it is wired
```mermaid
flowchart TD
  C["WormholyConstructor.m"] --> S["MethodSwizzling.m"]
  S --> P["CustomHTTPProtocol.swift"]
  P --> St["Storage.swift"]
  St --> V["RequestsView.swift"]
  V --> D["RequestDetailView.swift"]
  D --> U["ShareUtils.swift"]
```

## Trying it
```bash
pod 'Wormholy', :configurations => ['Debug']
```

## Cost and gotchas
iOS 16+, Xcode 15+.
Must be removed from production builds; captured requests may contain secrets.

## What it is not
It is not an external proxy: it only sees the app's own traffic.
Background sessions are not captured.

## Alternatives
None named in the README.

## For you
Skip it outside iOS development: no use in a data or MLOps workflow.
