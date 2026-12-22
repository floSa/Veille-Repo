# BenderBlog/traintime_pda

> **Flutter app** that brings together university services for students of Xidian University.

## The problem
Timetable, grades and campus life information are spread across several systems.

## What it actually does
Shows classes, exams, grades, free rooms, library, dormitory electricity and campus map.
The pages rely on controllers, then on `lib/repository`, which queries the school's systems.
No telemetry; Android and iOS, with community Windows and Linux builds.

## How it is wired
```mermaid
flowchart TD
  MN["lib/main.dart"] --> PG["lib/page"]
  PG --> CT["lib/controller"]
  CT --> RP["lib/repository"]
  RP --> MD["lib/model"]
  PB["pigeon_bridge"] --> IO["ios/ClasstableWidget"]
  MN --> AD["android/app"]
```

## Trying it
No command documented; the README only cites Flutter 3.47.0 as the build environment.

## Cost and gotchas
Restricted to Xidian accounts; documentation in Chinese.
Per-file MPL-2.0 licence, with MIT or Apache-2.0 parts; check the `SPDX` header.

## What it is not
Not a universal app, nor an official one of the university.

## Alternatives
None named in the README.

## For you
Skip: a service specific to one campus; only the timetable components are reusable.
