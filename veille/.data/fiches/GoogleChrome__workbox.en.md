# GoogleChrome/workbox

> **JavaScript service worker libraries for progressive web apps.**

## The problem
Writing a service worker's caching and offline mode by hand is error-prone.

## What it actually does
Provides routing, precaching and caching strategies, plus `workbox-build` and `workbox-cli` to generate the service worker.

## How it is wired
```mermaid
flowchart TD
  C["workbox-core"] --> R["workbox-routing"]
  C --> P["workbox-precaching"]
  P --> B["workbox-build"]
  B --> CLI["workbox-cli"]
  GP["gulp-tasks"] --> C
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. A badly configured cache can serve stale versions to users.

## What it is not
Not an application framework. The README announces a takeover by Chrome's Aurora team, with no roadmap.

## Alternatives
None named in the README.

## For you
Useful only if a web demonstrator has to work offline.
