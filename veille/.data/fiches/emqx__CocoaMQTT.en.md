# emqx/CocoaMQTT

> **MQTT 3.1.1 and 5.0 client** in Swift for iOS, macOS, tvOS and visionOS.

## The problem
An Apple app that exchanges messages with a broker has to handle frames, TLS, reconnection and WebSocket.

## What it actually does
The library encodes and decodes packets, handles keep-alive and reconnection, and transports over TCP or WebSocket.
TLS covers private authorities and mutual TLS. The 2.x branch is in long-term support, 3 is developed on `master`.

## How it is wired
```mermaid
flowchart TD
  C["CocoaMQTT5.swift"] --> S["CocoaMQTTSocket.swift"]
  C --> W["CocoaMQTTWebSocket.swift"]
  S --> R["CocoaMQTTReader.swift"]
  W --> R
  R --> F["Frame.swift"]
  C --> K["KeepAliveController"]
```

## Trying it
```bash
pod install
cd Examples
```

## Cost and gotchas
You need an MQTT broker and Xcode.
The 1 MiB per WebSocket message limit has to be raised, and CocoaPods does not work on visionOS.

## What it is not
It is neither a broker nor a cross-platform library outside Apple.
The licence must be read, since GitHub does not identify it.

## Alternatives
Not documented: the README only cites its dependencies.

## For you
Skip for a data profile, unless you write an Apple app that consumes IoT streams, in which case TLS handling is documented.
