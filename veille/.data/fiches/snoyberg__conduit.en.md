# snoyberg/conduit

> **Haskell library** for constant-memory stream processing, for files and network.

## The problem
Lazy lists handle effects and resource release poorly on large volumes.

## What it actually does
You compose sources, transformations and sinks with the `.|` operator. Elements go through the chain one by one, on the consumer's demand. Companion packages add files, compression, network and processes. The README serves as a tutorial.

## How it is wired
```mermaid
flowchart TD
  PI["Internal/Pipe.hs"] --> IC["Internal/Conduit.hs"]
  IC --> FU["Fusion.hs"]
  FU --> CB["Combinators.hs"]
  CB --> CD["Conduit.hs"]
  CD --> EX["conduit-extra"]
  CD --> RT["resourcet"]
```

## Trying it
```bash
#!/usr/bin/env stack
-- stack script --resolver lts-12.21
```

## Cost and gotchas
Requires Haskell and Stack. The examples target version 1.3 and LTS 12, both old. No licence detected, check before use.

## What it is not
Not a distributed stream engine: everything runs in a single program.

## Alternatives
None cited in the README.

## For you
Skip unless you have a Haskell project; the idea of a consumer-driven stream is still good reading.
