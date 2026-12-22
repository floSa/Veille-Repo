# Baseflow/flutter-permission-handler

> **Flutter plugin** for requesting system permissions, aimed at mobile developers.

## The problem
Each platform handles permissions its own way.

## What it actually does
Exposes a single API in `permission_handler`.
Federated architecture: a common interface and per-platform implementations.
Android and iOS are included; Windows and web have their own packages.

## How it is wired
```mermaid
flowchart TD
  PH["permission_handler.dart"] --> PI["platform_interface"]
  PI --> MM["method_channel_permission_handler.dart"]
  MM --> AN["PermissionManager.java"]
  MM --> AP["strategies Apple"]
  MM --> WN["windows_plugin.cpp"]
  PI --> HT["web_delegate.dart"]
```

## Trying it
No command documented here; usage is detailed in `permission_handler/README.md`.

## Cost and gotchas
Free, MIT. Flutter SDK required; permissions must also be declared on the native side depending on the platform.

## What it is not
Not a way around permissions: the user still decides.
Unusable outside Flutter.

## Alternatives
No alternative named in the README.

## For you
Skip it: a Flutter mobile component, unrelated to data work.
