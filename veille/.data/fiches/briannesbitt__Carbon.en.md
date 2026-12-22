# briannesbitt/Carbon

> **DateTime extension** in PHP for handling dates and durations, in many languages.

## The problem
The native DateTime API is verbose for comparing, adding durations or displaying "two minutes ago".

## What it actually does
Provides mutable and immutable classes, intervals and periods.
Displays relative durations in more than 200 languages.
Lets you freeze "now" with `setTestNow` for tests.

## How it is wired
```mermaid
flowchart TD
  CMP["composer.json"] --> SC["src/Carbon"]
  LZ["lazy/Carbon"] --> SC
  BIN["bin/carbon"] --> SC
  TL["tests/Localization"] --> SC
  PU["phpunit.xml.dist"] --> TC["tests/Carbon"]
  TC --> SC
  PHS["phpstan.neon et psalm.xml"] --> SC
```

## Trying it
```bash
composer require nesbot/carbon
```

## Cost and gotchas
Free; commercial support via Tidelift. Requires PHP, and the repository is migrating to CarbonPHP/carbon: look for issues in both places.

## What it is not
Not a Python library or a scheduler.
It does not replace time zone handling on the database side.

## Alternatives
No alternative named in the README.

## For you
Skip outside a PHP project: in data and AI, this need is handled within the Python ecosystem.
