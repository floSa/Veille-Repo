# twitter/the-algorithm

> **Code of X's recommendation system**, to be read as an ML engineering case study.

## The problem
Large-scale recommendation architectures are rarely published; people guess them from articles.

## What it actually does
Services and jobs that select, rank and filter posts: candidate sources, light then heavy ranking, visibility filters.
Embedding models (SimClusters, TwHIN) and a model server in Rust (navi).
Covers the "For You" feed and notifications.

## How it is wired
```mermaid
flowchart TD
  user(("X user")) --> home["home-mixer"]
  home --> search["search index"]
  home --> mixer["tweet-mixer"]
  home --> heavy["heavy-ranker"]
  search --> light["light-ranker"]
  home --> visibility["visibility-filters"]
  home --> signals["user-signal-service"]
```

## Trying it
No documented command: Bazel BUILD files exist, with no BUILD or WORKSPACE at the root.

## Cost and gotchas
Free under AGPL-3.0. Not runnable as is: neither data nor a complete build.

## What it is not
Not a reusable recommendation library, nor necessarily the code in production today. The `twml` framework is a legacy of TensorFlow v1.

## Alternatives
No alternative repository named in the README.

## For you
Read it for the candidates, ranking, filtering breakdown, which carries over to your systems; do not try to run it.
