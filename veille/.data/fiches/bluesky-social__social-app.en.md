# bluesky-social/social-app

> **Code of the Bluesky application** (web, iOS, Android), client of the decentralized social network AT Protocol.

## The problem
Without reference code, building a complete social client on AT Protocol means rediscovering everything.

## What it actually does
React Native application in TypeScript: `src/App.tsx` mounts the navigation, which displays screens fed by state and libraries.
Calls follow the `app.bsky.*` lexicon schemas.
Native modules extend iOS and Android.
Side services handle the web (in Go), links, preview cards and embedding.

## How it is wired
```mermaid
flowchart TD
  APP["src/App.tsx"] --> NAV["src/Navigation.tsx"]
  NAV --> SCR["src/screens"]
  SCR --> COM["src/components"]
  SCR --> STA["src/state"]
  STA --> LIB["src/lib"]
  LIB --> LEX["lexicons/app"]
  WEBS["bskyweb : serveur Go"] --> APP
```

## Trying it
No command documented in the README; it points to the build instructions.

## Cost and gotchas
Free code under MIT, but illustrations, icons and brand are not: read ASSETS.md before any fork. No build support.

## What it is not
Not the server or the protocol: those live in other repositories (`atproto`).
Contributions may go unanswered.

## Alternatives
No alternative named in the README.

## For you
Skip for data or MLOps, since it is a consumer application; useful only for studying a large React Native codebase or the AT Protocol schemas.
