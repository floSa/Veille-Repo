# jksalcedo/librefind

> **Android application that spots installed proprietary software and suggests free equivalents.**

## The problem
Doing without Google means inventorying your applications and looking for free replacements one by one.

## What it actually does
Analyzes installed packages locally and computes a sovereignty score.
Queries a community Supabase database to suggest free alternatives.
Lets you submit and verify entries, with points and badges.

## How it is wired
```mermaid
flowchart TD
  a1["app/src"] --> s2["supabase/functions"]
  s1["supabase/migrations"] --> s2
  c3["sync-dev.yml"] --> c2["scripts/sync-fdroid.mjs"]
  c2 --> c1["scripts/export-catalog.mjs"]
  c1 --> s1
  b1["app/build.gradle.kts"] --> a1
```

## Trying it
No documented command: install the application from F-Droid.

## Cost and gotchas
Free. Requests the `QUERY_ALL_PACKAGES` permission and network access to Supabase.

## What it is not
It is not an uninstall tool nor a fully offline analysis. The README announces that it will no longer work on certified Android devices after 2026/2027.

## Alternatives
No alternative named in the README.

## For you
Skip, because it is a phone privacy aid, with no value for data or AI.
