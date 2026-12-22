# oasisfeng/island

> Android profile management app (DPC) with an API open to third-party apps.

## The problem
Android allows only one DPC app at a time, and switching is costly.

## What it actually does
The `engine` module holds the profile and device privileges.
An API, defined in the `Api` class, opens these capabilities to other apps with permission.
Modular build via `assembly`.

## How it is wired
```mermaid
flowchart TD
  ASM["assembly"] --> ENG["engine"]
  ASM --> MOB["mobile"]
  MOB --> SHR["shared"]
  ENG --> SHR
  OPN["open"] --> SHR
  INS["installer"] --> ENG
```

## Trying it
No command documented: clone `deagle` next to the repository, then build with Gradle.

## Cost and gotchas
Free, Apache-2.0. The build depends on a second repository; 721 open issues.

## What it is not
Not root.
The README does not describe user-side usage.

## Alternatives
No alternative named in the README.

## For you
Skip: Android profile management, poorly maintained and outside your field.
