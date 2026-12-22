# jiangtian616/JHenTai

> Flutter **manga reader** for the E-Hentai site, on mobile and desktop.

## The problem
The existing applications for this site had bugs, according to the author.

## What it actually does
Search, online reading, downloads with resume, local reading, favorites and ratings.
Three screen layouts and fingerprint unlock.
Built with GetX, Dio and Drift.

## How it is wired
```mermaid
flowchart TD
  P["Pages"] --> S["Services"]
  S --> N["Network"]
  S --> D["Database"]
  D --> DAO["DAO"]
  ST["Settings"] --> L["Local Storage"]
```

## Trying it
```bash
sudo dnf install -y jhentai
```
After adding the RPM repository indicated in the README; otherwise download the APK, IPA or zip from the releases.

## Cost and gotchas
Free, Apache-2.0. macOS and Linux versions unmaintained; iOS requires manual signing.

## What it is not
Not a generic reader: it targets a site with adult content.
Originally a Flutter learning project, still under development.

## Alternatives
not documented in the README.

## For you
Skip: adult content application unrelated to your job.
