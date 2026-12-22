# rebane2001/xikipedia

> **Social-network-style feed** over Simple Wikipedia, with local recommendation, for those curious about algorithms.

## The problem
Recommendation feeds are assumed to be reserved for machine learning and collective data.
How they work remains opaque.

## What it actually does
Each article carries categories whose scores change with scrolling, likes and clicks.
From 10,000 randomly drawn articles, it picks by weighting, maximum or pure chance.
Everything runs locally and offline.

## How it is wired
```mermaid
flowchart TD
  PD["process_data.py"] --> DATA["smoldata.json.br"]
  DATA --> IDX["index.html"]
  IDX --> SW["sw.js"]
  SW --> DATA
  MAN["app.webmanifest"] --> IDX
```

## Trying it
No command documented: the service is online at xikipedia.org.

## Cost and gotchas
Free. The code is under AGPL-3.0, the Wikipedia data falls under a different license. Regenerating the data requires WikiMedia dumps.

## What it is not
Not a collaborative recommender system nor a learned model. It is a demonstration with fixed rules.

## Alternatives
None cited in the README.

## For you
Worth watching as a teaching demonstration of recommendation without ML, useful as a baseline before a model.
