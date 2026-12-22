# deltachat/deltachat-android

> Android **client** of the Delta Chat messenger.

## The problem
Not detailed in the README: having Delta Chat on Android.

## What it actually does
Android interface that calls the Chatmail core library through a JNI bridge. Two build variants, Google Play and free.

## How it is wired
```mermaid
flowchart TD
  B["build.gradle"] --> M["src/main"]
  GP["src/gplay"] --> M
  F["src/foss"] --> M
  M --> J["jni/dc_wrapper.c"]
  J --> C["bibliothèque Chatmail"]
  S["scripts"] --> B
```

## Trying it
No documented command: see BUILDING.md or get.delta.chat.

## Cost and gotchas
not documented

## What it is not
Does not contain the messaging core, which is in another repository. Only concerns Android.

## Alternatives
not documented

## For you
Skip it: consumer messaging app, with no data or MLOps use.
