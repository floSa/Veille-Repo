# fumiama/copymanga

> **Third-party Android application** for reading and downloading manga from a Chinese service.

## The problem
The author wants a client limited to the basic functions, apart from the official application.

## What it actually does
Browses the home page, categories and ranking, searches and reads manga.
Tracks progress locally and in the cloud.
Downloads chapters as a `zip` of `webp` images.
Uses the official application's API.

## How it is wired
Simplified diagram based on the diagram provided.
```mermaid
flowchart TD
  SG["settings.gradle"] --> AB["app/build.gradle"]
  BG["build.gradle"] --> AB
  AB --> SRC["app/src"]
  AB --> LIB["app/libs"]
  SRC --> FL["fastlane/metadata"]
```

## Trying it
No documented command; the application is distributed on F-Droid.

## Cost and gotchas
Free, GPL-3.0. The content comes from the official service and the author disclaims all responsibility.
Downloading is described as slow and error-prone.

## What it is not
Not the official application nor all of its functions.
It stops working if the service's API changes.

## Alternatives
No alternative repository named; the README points to the official version.

## For you
Skip it: a leisure reading application depending on a third-party service, of no data or AI interest.
