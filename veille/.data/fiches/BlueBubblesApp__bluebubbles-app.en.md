# BlueBubblesApp/bluebubbles-app

> **Cross-platform client** that brings iMessage to Android, Windows, Linux and the web.

## The problem
iMessage is reserved for Apple devices, which excludes the other members of a conversation.

## What it actually does
Flutter client that connects to a BlueBubbles server running on a Mac.
It sends and receives messages, media and reactions, with threads and themes.
An optional "Private API" setup adds typing indicators, effects and group management.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> app["lib/app"]
  app --> svc["lib/services"]
  app --> help["lib/helpers"]
  svc --> db["lib/database"]
  db --> models["lib/models"]
```

## Trying it
No command documented: install the server on the Mac, then the client from the releases or an app store.

## Cost and gotchas
Free application, but you need a Mac switched on (or a macOS VM) and an active Apple ID.
The Private API features require additional setup.

## What it is not
It is not a standalone iMessage service: without a server on a Mac, nothing works.
It is not an Apple product.

## Alternatives
No alternative named in the README.

## For you
Skip it: personal messaging unrelated to data, which also requires a dedicated Mac.
