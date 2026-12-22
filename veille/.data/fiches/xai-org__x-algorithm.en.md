# xai-org/x-algorithm

> **Code** of X's "For You" feed: retrieval, transformer ranking and visibility filtering.

## The problem
Large-scale recommendation systems are rarely visible.
Without the code, you do not know how candidates, scores and filters chain together.

## What it actually does
`home-mixer` assembles the feed: posts from followed accounts (`thunder`), out-of-network (`phoenix`, `simclusters`), popular ones.
Phoenix predicts the probability of each action, then the weights combine these predictions into a score.
`vm-ranker` diversifies with a determinantal point process; `visibility-filtering` shows, hides or warns.
The Phoenix training code and a synthetic data generator are included.

## How it is wired
```mermaid
flowchart TD
  T["thunder"] --> H["home-mixer"]
  P["phoenix"] --> H
  S["simclusters"] --> H
  H --> V["vm-ranker"]
  V --> F["visibility-filtering"]
  B["botmaker et scarecrow"] --> F
  A["agatha et bdsm"] --> F
```

## Trying it
No command documented in the supplied excerpt of the README. The code is for reading; `phoenix/` allows a demonstration training run on synthetic data.

## Cost and gotchas
Free, Apache-2.0. No end-to-end run instructions were read; real data is not provided.
Some moderation rules are deliberately absent.

## What it is not
Not a turnkey deployable system.
The published defaults do not necessarily tell what runs in production: see the section on experiments.
The weights multiply predicted probabilities, not raw counts.

## Alternatives
None named in the README.

## For you
Worth reading for the design of a staged recommender (candidates, ranking, filters, diversity): a concrete reference for an ML engineer.
