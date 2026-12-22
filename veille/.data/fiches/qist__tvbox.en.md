# qist/tvbox

> **Collection of video source configuration files for TVBox players.**

## The problem
These players are empty without files describing the video and live sources.

## What it actually does
Gathers JSON files pointing to sources in JS or Python and to jar archives, channel lists, and a local generation script.

## How it is wired
```mermaid
flowchart TD
  J["jsm.json"] --> JS["js"]
  J --> PY["py"]
  F["fty.json"] --> XB["XBPQ"]
  X["xiaosa"] --> JAR["custom_spider.jar"]
  TL["tools/build_local.py"] --> JS
```

## Trying it
No command documented.

## Cost and gotchas
Free, but the content comes from third parties with no guarantee of legality; the author asks that it not be used in mainland China. Opaque jars are executed.

## What it is not
Not a player and not a legal video service. The validity of the sources is not guaranteed.

## Alternatives
- FongMi/Release: the recommended app for reading these configurations, not a substitute for the collection.

## For you
Avoid: legal risk and unverifiable third-party code, with no data value.
