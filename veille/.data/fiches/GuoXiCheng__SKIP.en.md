# GuoXiCheng/SKIP

> **Android application that automatically taps « skip »** on app launch advertisements.

## The problem
Splash advertisements force you to aim at a tiny button at every launch.

## What it actually does
Uses the Android accessibility service and YAML rules, with subscription to rule sources.
The documentation site provides screen inspection tools for writing new rules.

## How it is wired
```mermaid
flowchart TD
  APP["app/"] --> APK["apk/"]
  YML["scripts/yaml-check.ts"] --> APP
  REL["scripts/release-file.ts"] --> APK
  IDX["scripts/index.ts"] --> YML
  INSP["docs/inspect"] --> VP["docs/.vitepress"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. The accessibility service sees the whole screen: grant it only if you trust it. Some coordinates are only valid for the captured resolution.

## What it is not
Not an ad blocker: the advertisement loads, the application only clicks. Documentation in Chinese.

## Alternatives
None named in the README.

## For you
Skip: a phone utility centred on Chinese applications, nothing for your job.
