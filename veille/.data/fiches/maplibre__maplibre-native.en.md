# maplibre/maplibre-native

> A GPU-accelerated vector map library for mobile and desktop applications.

## The problem
Mapbox GL Native left open source in 2020.

## What it actually does
Displays vector tiles on Android, iOS, Node.js, Linux, Windows and macOS.
C++ core with shaders, adapted per platform.
Qt and Compose through dedicated projects.

## How it is wired
```mermaid
flowchart TD
  INC["include/mln"] --> SRC["src/mln"]
  SH["shaders"] --> SRC
  AND["platform/android"] --> INC
  IOS["platform/ios"] --> INC
  BZL["Bazel / CMake"] --> SRC
  TST["render-test"] --> SRC
```

## Trying it
```bash
bazel run //platform/ios:xcodeproj --@rules_xcodeproj//xcodeproj:extra_common_flags="--//:renderer=metal"
xed platform/ios/MapLibre.xcodeproj
```

## Cost and gotchas
You need a tile provider and a style; the demo URL is not for production.

## What it is not
Not a map service, nor the web version.

## Alternatives
- maplibre-native-qt: Qt integration.
- MapLibre Compose: cross-platform Compose interface.

## For you
Worth watching if a geographic data project has a native application; no need for analysis.
