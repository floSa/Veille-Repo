# exyte/Chat

> **SwiftUI component** for a messaging interface, for iOS application developers.

## The problem
Building bubbles, input, media, audio and menus for a messaging app takes a lot of repetitive work.

## What it actually does
Displays paginated messages, markdown text, photos, videos, audio, documents, locations, reactions and replies. The interface is customisable. The send function calls your closure: networking is up to you.

## How it is wired
```mermaid
flowchart TD
  A["Package.swift"] --> B["Sources/ExyteChat"]
  C["ChatExample"] --> B
  D["ChatFirestoreExample"] --> B
  E["ExyteChatTests"] --> B
```

## Trying it
No shell command. The minimal usage is `ChatView(messages: messages) { draft in ... }`.

## Cost and gotchas
Swift Package on iOS. Version 3 renames several options, which must be migrated. Live location only propagates to others if your code transmits it.

## What it is not
Not a messaging service: no server, no storage, no synchronisation.

## Alternatives
None cited in the README.

## For you
Skip: a mobile component, useful only to dress up a conversational assistant on iOS.
