# bluesky-social/atproto

> **Reference implementation** in TypeScript of Bluesky's decentralized social protocol AT.

## The problem
Closed social networks lock out third-party clients and feeds.
Implementing a federated protocol without a reference takes a long time.

## What it actually does
Publishes @atproto npm packages: typed lex SDK, OAuth, identity, signing, repositories, firehose.
Contains the PDS, bsky AppView, bsync and ozone moderation services.
Lexicon schemas in JSON describe the APIs.

## How it is wired
```mermaid
flowchart TD
  LX["lexicons"] --> SDK["packages/lex"]
  SDK --> PDS["packages/pds"]
  SDK --> BSKY["packages/bsky"]
  SDK --> OZ["packages/ozone"]
  OA["packages/oauth"] --> PDS
  PDS --> S["services/pds"]
  BSKY --> SB["services/bsky"]
```

## Trying it
No command documented in the README: see CONTRIBUTING.md and the package READMEs.

## Cost and gotchas
Free. The test AppView uses PostgreSQL.
Bluesky's production data layer is not published.

## What it is not
Not the Bluesky app (social-app repository) nor the Go code (indigo).
The app.bsky lexicons copied here may be out of date.

## Alternatives
bluesky-social/pds: to simply host your own data server.
bluesky-social/indigo: the Go implementation.

## For you
Watch it: the public firehose is an interesting data source for NLP or streaming projects, with no urgency.
