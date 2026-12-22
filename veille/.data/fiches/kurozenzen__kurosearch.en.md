# kurozenzen/kurosearch

> **Web app** for browsing Rule34's adult content, without an account.

## The problem
The author finds browsing Rule34 unintuitive.

## What it actually does
Search bar and results with a full-screen view.
Preferences and favourites stored in IndexedDB, syncable to Google Drive.
A SvelteKit application.

## How it is wired
```mermaid
flowchart TD
Q["query/+page.svelte"] --> SB["searchbar"]
Q --> RS["results"]
SB --> SE["search-builder.ts"]
SE --> API["ApiClient.ts"]
FAV["favourites"] --> ST["persistent.state"]
ST --> IDB["idb.ts"]
ST --> DR["drive-sync.ts"]
```

## Trying it
No documented command.

## Cost and gotchas
Free; syncing requires a Google account.
Explicit adult content; no license.

## What it is not
Not a content source: an interface on top of a third-party site.
Unsuitable for a professional setting.

## Alternatives
None named in the README.

## For you
Skip it: adult content, with no data or MLOps use.
