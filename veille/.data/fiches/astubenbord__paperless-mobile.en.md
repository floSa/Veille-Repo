# astubenbord/paperless-mobile

> **Mobile client for paperless-ngx**, to scan, file and retrieve your documents on the phone.

## The problem
Managing paperless-ngx in a mobile browser is slow and tedious.

## What it actually does
Views, adds, edits and deletes documents, manages tags, scans and uploads, offers an inbox and filtered search. Multiple accounts, biometrics, mTLS and 2FA.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> R["lib/routing"]
  R --> F["lib/features"]
  F --> C["lib/core"]
  F --> API["lib/api paperless_api.dart"]
  SP["paperless-ngx-api-v9.yaml"] --> G["generate_models.sh"]
  G --> API
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need a paperless-ngx server, and the `Users -> View` and `UISettings -> View` permissions for each user. Behind a reverse proxy, raise the upload limit, otherwise large files fail silently.

## What it is not
Not a standalone document manager: without a paperless-ngx server, the app is useless. 135 open issues to review before adoption.

## Alternatives
- The paperless-ngx web interface in a mobile browser, cited as slower.

## For you
Watch only if you already host paperless-ngx: a personal convenience, with no contribution to a pipeline.
