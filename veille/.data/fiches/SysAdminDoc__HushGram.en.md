# SysAdminDoc/HushGram

> **Morphe patches** for Instagram on Android, to hide ads and suggestions and add settings.

## The problem
The official app imposes ads, suggestions and trackers, with no settings to turn them off.

## What it actually does
Applies 217 patches to an Instagram APK supplied by the user, directly on the phone.
Adds a settings screen: hiding Meta AI and ads, cleaning shared links, downloading reels and stories, viewing without appearing in the viewer list.
Most options are off at first.

## How it is wired
```mermaid
flowchart TD
  STUB["patches/stub"] --> SRC["patches/src"]
  SH["extensions/shared"] --> IG["extensions/instagram"]
  IG --> SRC
  SRC --> REL["scripts/release"]
  REL --> BUNDLE["patches-bundle.json"]
  REL --> LIST["patches-list.json"]
```

## Trying it
No command in the README. You install Morphe Manager 2.11.0 or later, add the source `github.com/SysAdminDoc/HushGram`, then patch Instagram 459.0.0.47.68.

## Cost and gotchas
Meta's terms forbid modified apps: the account may be disabled. You must uninstall the official Instagram and back up the signing key.

## What it is not
Neither a ready-to-install APK nor a project linked to Meta or Morphe. Does not post or follow on your behalf. Tied to a specific Instagram version.

## Alternatives
- Hushfacebook: the same approach for Facebook, basis of HushGram.

## For you
Skip: no data or AI value, and a real risk to your account.
