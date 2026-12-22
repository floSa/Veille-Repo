# google/google-api-javascript-client

> Documentation and examples for the JavaScript client of the Google APIs, for web applications.

## The problem
Calling Google APIs from the browser requires handling authentication and requests.

## What it actually does
The repository contains guides (authentication, batching, discovery, promises) and sample pages.
The code of the `gapi` client is not there.

## How it is wired
```mermaid
flowchart TD
  ST["docs/start.md"] --> AU["docs/auth.md"]
  ST --> BA["docs/batch.md"]
  AU --> AS["authSample.html"]
  DI["docs/discovery.md"] --> SS["simpleRequest.html"]
  RF["docs/reference.md"] --> AN["samples/analytics"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Free, but the APIs called are subject to Google's quotas and terms.
Archived repository, with no update since 2024.

## What it is not
Not the library's source code: you can neither fix nor audit it here.
The AdSense and Analytics examples target old API versions.

## Alternatives
No alternative named in the README; `@types/gapi` only serves TypeScript autocompletion.

## For you
Skip: an archived, documentation-only repository, useless for querying Google services from Python.
