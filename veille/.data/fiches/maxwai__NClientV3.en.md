# maxwai/NClientV3

> **An unofficial Android client for the adult manga site NHentai.**

## The problem
The site is awkward to browse from a mobile browser, with no convenient downloading or favourites.

## What it actually does
Browses, searches by words or tags, includes or excludes tags.
Downloads, adds to favourites and locks the application with a PIN code.
It is a fork of NClientV2.

## How it is wired
```mermaid
flowchart TD
  sett["settings.gradle.kts"] --> appb["app/build.gradle.kts"]
  appb --> appsrc["app/src"]
  upd["scripts/update_tags.py"] --> tjson["data/tags.json"]
  tjson --> appsrc
  crow["crowdin.yml"] --> appsrc
```

## Trying it
No documented command: install the APK from the published releases.

## Cost and gotchas
Free. Android 8 minimum, with a separate `pre28` APK whose support will be reduced. Adult content only.

## What it is not
It is not an official application: a change to the site can break it. No content is hosted by the repository.

## Alternatives
No alternative named in the README, apart from the original NClientV2 project.

## For you
Skip it, since it is an adult reading application with no professional use.
