# EltonChou/TwitterMediaHarvest

> **A browser extension that downloads images and videos from X in one click.**

## The problem
X offers no simple download of media at original size.

## What it actually does
Downloads at original size without login or third-party service.
Customisable file name and download history.
Automatic reveal of sensitive content, optional.
Integrates with Aria2 Explorer.

## How it is wired
```mermaid
flowchart TD
  W["webpack.config.mjs"] --> M["manifest.json"]
  M --> E["eventHandlers"]
  E --> D["domain eventPublisher.ts"]
  D --> I["infra browserNotifier.ts"]
  P["pages options et popup"] --> L["libs storageProxy.ts"]
  T["e2e/features"] --> P
```

## Trying it
No documented command.

## Cost and gotchas
Free. Licence not identified by GitHub.
Downloaded media remain subject to their authors' rights.

## What it is not
It is not a bulk collection tool or an X extraction API.

## Alternatives
None named in the README.

## For you
Skip it for building a dataset, since it works click by click, one medium at a time.
