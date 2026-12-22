# firebase/flutterfire

> **Official Flutter plugins giving access to Firebase services, for developers of cross-platform applications.**

## The problem
Calling Firebase from Flutter would mean writing your own bridge to each native SDK.
The work would have to be redone per platform.

## What it actually does
A monorepo of one plugin per product: Auth, Firestore, Realtime Database, Storage, Messaging, Functions, Analytics, Crashlytics, Remote Config, Data Connect.
Each plugin relays calls and results to the native implementation.
Android and iOS are covered, the web depending on the product, macOS in beta, Windows for development only.

## How it is wired
```mermaid
flowchart TD
  APP["Application Flutter"] --> CORE["firebase_core"]
  APP --> AUTH["firebase_auth"]
  APP --> FS["cloud_firestore"]
  APP --> AI["firebase_ai"]
  FS --> STR["QuerySnapshotsStreamHandler"]
  AUTH --> FB["Services Firebase"]
  FS --> FB
  AI --> FB
```

## Trying it
No command documented in the README; it points to the documentation on adding Firebase to a Flutter app and to a codelab.

## Cost and gotchas
A Firebase project is required, with usage-based billing beyond the free tier.
Production on Windows is not supported.

## What it is not
Not a standalone or self-hostable backend: everything goes to Google.
Firebase UI and the Firestore ODM live in other repositories.

## Alternatives
None cited in the README.

## For you
Ignore it on the data / AI / MLOps side: the only interest is calling Firebase AI from a Flutter app.
