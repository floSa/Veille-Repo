# Automattic/wordpress-activitypub

> WordPress plugin that connects a blog to the fediverse, so it can be followed and commented on.

## The problem
A blog stays isolated: readers on Mastodon and the like can neither follow it nor reply to it directly.

## What it actually does
Delivers posts to subscribers via ActivityPub and receives replies as comments.
Exposes REST controllers; handlers process incoming activities.
React blocks and admin screens manage followers and settings.

## How it is wired
```mermaid
flowchart TD
  MAIN["activitypub.php"] --> INC["includes/"]
  INC --> REST["includes/rest/"]
  REST --> HAND["includes/handler/"]
  HAND --> COLL["includes/collection/"]
  SRC["src/ blocs React"] --> REST
  INTEG["integration/"] --> INC
```

## Trying it
No command documented; a demo is available in WordPress Playground.

## Cost and gotchas
You need a WordPress site. The scope of protocol support is described in `FEDERATION.md`.

## What it is not
It is not a full fediverse server: it federates an existing blog.

## Alternatives
No alternative named in the README.

## For you
Skip it: social publishing for WordPress, useful only if your tech blog runs on it.
