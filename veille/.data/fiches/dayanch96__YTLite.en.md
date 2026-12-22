# dayanch96/YTLite

> **Modification of the YouTube app** on iOS with more than a hundred options.

## The problem
The official app offers little control over the interface, the player and content export.

## What it actually does
Injects settings into YouTube: downloads, feed and tab customisation, gestures, default quality, SponsorBlock. The build goes through a GitHub Actions workflow launched from a fork.

## How it is wired
```mermaid
flowchart TD
  main["YTLite.x"] --> ud["YTLUserDefaults.m"]
  set["Settings.x"] --> ud
  main --> ns["NSBundle+YTLite.m"]
  ns --> bun["YTLite.bundle"]
  side["Sideloading.x"] --> ns
  mk["Makefile"] --> main
```

## Trying it
No command: fork, run the "Create YouTube Plus app" workflow with a decrypted IPA that you supply.

## Cost and gotchas
Subscription required since version 5.2. The decrypted IPA is not provided for legal reasons; no licence declared.

## What it is not
Not an official app nor authorised by YouTube, with a risk to the account and with regard to the terms of use.

## Alternatives
None named as a substitute in the README.

## For you
Skip it: paid, legally fragile and unrelated to your job.
