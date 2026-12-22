# firebase/quickstart-ios

> **Sample iOS applications** showing the Firebase APIs in Swift and Objective-C.

## The problem
Documentation alone does not show a complete project that builds with each service.

## What it actually does
Each product folder is a standalone Xcode project.
Covers authentication, Firestore, storage, messaging, Crashlytics, Firebase AI, Data Connect and others.
Each sample reads its own `GoogleService-Info.plist`.
Scripts install the prerequisites and check style.

## How it is wired
Simplified diagram based on the code diagram.
```mermaid
flowchart TD
  gs["GoogleService-Info.plist"] --> ai["FirebaseAIExample"]
  gs --> fs["FirestoreSwiftUIExample"]
  gs --> au["AuthenticationExample"]
  sc["scripts/install_prereqs"] --> tu["TestUtils"]
  sh["scripts/style.sh"] --> st["storage/Shared"]
```

## Trying it
```bash
brew install mint
mint bootstrap
./scripts/style.sh
```

## Cost and gotchas
macOS with Xcode, and a Firebase project to create with the right bundleID per sample.
Billing follows Firebase pricing, not detailed here.

## What it is not
Not the Firebase SDK itself.
Not a production-ready application base.

## Alternatives
No alternative named in the README.

## For you
Ignore it, unless you have to integrate Firebase AI into an iOS app: the corresponding sample then serves as a starting point.
