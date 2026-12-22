# ubuntu/app-center

> Ubuntu's **application store** written in Flutter, for desktop users.

## The problem
Snap and deb packages have different sources, which complicates searching and installing.

## What it actually does
An interface that unifies snaps and deb packages through snapd and PackageKit, with AppStream for metadata. A coordinator manages install operations. A gRPC client fetches ratings.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.dart"] --> PG["pages store"]
  PG --> OPS["package_operation_coordinator.dart"]
  OPS --> MAP["package_mapping_resolver.dart"]
  MAP --> SNAP["snapd_service.dart"]
  MAP --> DEB["packagekit_service.dart"]
  PG --> APS["appstream_service.dart"]
  PG --> RAT["app_center_ratings_client"]
```

## Trying it
No documented command.

## Cost and gotchas
Free. The README points to the contribution guide and describes neither installation nor building.

## What it is not
Not a package manager: it relies on snapd and PackageKit. It targets the Ubuntu ecosystem.

## Alternatives
None cited in the README.

## For you
Skip: useful day to day on Ubuntu but brings nothing to data or AI work.
