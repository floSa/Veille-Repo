# jqssun/android-helium-browser

> Android browser based on Chromium and Vanadium, with extensions, for privacy-conscious users.

## The problem
Common Android browsers do not accept desktop extensions.

## What it actually does
It installs extensions from the Chrome, Opera or Edge stores, or from a local file.
It takes over Vanadium's patches and adds more, including Manifest V2 support.
The repository provides the build scripts, not the Chromium code.
The project is now called Titanium.

## How it is wired
```mermaid
flowchart TD
  common["common.sh"] --> build["build.sh"]
  patch["patch.sh"] --> build
  args["args.gn"] --> build
  bun["extensions/bundle.py"] --> gn["extensions/BUILD.gn"]
  gn --> build
```

## Trying it
```shell
gh attestation verify *.apk -R jqssun/android-titanium-browser
```

## Cost and gotchas
Free; building it yourself requires a fork, GitHub Actions or an Ubuntu machine and your own signing key.

## What it is not
Not the equivalent of GrapheneOS with Vanadium, which the README recommends for better protection.
Unrelated to Helium for Linux.

## Alternatives
- Vanadium with GrapheneOS: for system-level hardening.

## For you
Skip: a personal browser choice, no use in data or AI.
