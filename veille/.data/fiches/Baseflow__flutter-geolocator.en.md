# Baseflow/flutter-geolocator

> **Flutter geolocation plugin** for Android, iOS, macOS, web and Windows.

## The problem
Getting the position requires different native code on each platform.

## What it actually does
Exposes a single API through a federated architecture.
Each platform has its implementation package behind a common interface, with native code.

## How it is wired
```mermaid
flowchart TD
  F["geolocator.dart"] --> I["platform_interface"]
  I --> A["geolocator_android"]
  I --> P["geolocator_apple"]
  I --> W["geolocator_web"]
  I --> WIN["geolocator_windows"]
  A --> J["GeolocatorPlugin.java"]
```

## Trying it
No command documented; see the README of the `geolocator` package.

## Cost and gotchas
You need a Flutter project. Location permissions must be handled per platform.

## What it is not
It is not a mapping or geocoding service, according to this README.

## Alternatives
None cited in the README.

## For you
Skip it, since it is a Flutter mobile building block unrelated to data analysis.
