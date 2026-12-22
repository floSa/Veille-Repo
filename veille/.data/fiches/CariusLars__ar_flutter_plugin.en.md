# CariusLars/ar_flutter_plugin

> **Flutter plugin** for collaborative augmented reality, on ARCore and ARKit, for mobile developers.

## The problem
Handling augmented reality separately on iOS and Android doubles the work.

## What it actually does
Exposes a Flutter view with session, object and anchor managers.
Places GLTF or GLB models on planes, with gestures and screenshots.
Cloud anchors share objects between devices through Google Cloud Anchor and Firebase.

## How it is wired
```mermaid
flowchart TD
  B["lib/widgets/ar_view.dart"] --> C["ar_session_manager.dart"]
  B --> D["ar_object_manager.dart"]
  B --> E["ar_anchor_manager.dart"]
  C --> F["ArFlutterPlugin.kt"]
  F --> G["AndroidARView.kt"]
  C --> I["SwiftArFlutterPlugin.swift"]
  E --> H["CloudAnchorHandler.kt"]
```

## Trying it
```bash
flutter pub add ar_flutter_plugin
```

## Cost and gotchas
Flutter and an ARCore- or ARKit-compatible device; iOS permissions to add to the Podfile.
Cloud anchors require a Google and Firebase setup. About 123 open issues, last push in 2024.

## What it is not
Not a full 3D engine or an actively maintained project.

## Alternatives
- arkit_flutter_plugin: iOS base only.
- arcore_flutter_plugin: Android base only.

## For you
Skip: stalled mobile augmented reality, unrelated to data or MLOps.
