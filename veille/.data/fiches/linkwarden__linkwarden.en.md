# linkwarden/linkwarden

> Self-hostable collaborative **bookmark manager** that archives pages, for individuals and teams.

## The problem
Useful articles disappear from the web and browser bookmarks are hard to share.

## What it actually does
Saves each page as a screenshot, PDF and single HTML file, offers reading and annotations, collections, tags, full-text search, per-member permissions and API keys. Optional tagging by local AI. Mobile apps and browser extension.

## How it is wired
```mermaid
flowchart TD
  EXT["apps/extension"] --> WEB["apps/web"]
  MOB["apps/mobile"] --> RT["packages/router"]
  WEB --> PR["schema.prisma"]
  WK["apps/worker"] --> PR
  WK --> FS["packages/filesystem"]
  DK["docker-compose.yml"] --> WEB
  DK --> WK
```

## Trying it
No documented command in the README, which points to the installation documentation and the demo.

## Cost and gotchas
Self-hosting is free but has to be maintained; the Cloud offer is by subscription. SSO is reserved for Enterprise and self-hosted users. Consider AGPL-3.0 if you modify and expose the service.

## What it is not
Not a simple lightweight bookmarking service: it needs a server, a database and storage for the archives.

## Alternatives
Not documented.

## For you
Worth watching to build an archived team monitoring feed queryable through an API, if self-hosting does not put you off.
