# frankmcsherry/blog

> Frank McSherry's **blog** on dataflow, Datalog, databases and differential privacy.

## The problem
The ideas behind incremental computation and scaling are scattered across dry papers.

## What it actually does
Collects dated Markdown posts, from 2014 to 2026.
Topics: Timely and Differential Dataflow, Materialize, Datalog, columnar storage, COST, differential privacy.
The README serves as a reverse-chronological table of contents.

## How it is wired
Simplified diagram based on the repository structure.
```mermaid
flowchart TD
  A["README.md"] --> B["posts/2014-12-15.md"]
  A --> C["posts/2017-03-01.md"]
  A --> E["posts/2020-06-06.md"]
  A --> H["posts/2025-12-03.md"]
  A --> K["posts/2026-03-19.md"]
```

## Trying it
No documented command. Read the posts from the README.

## Cost and gotchas
Free. The author warns that the oldest posts may be outdated.
No declared license: do not reuse text or code without permission.

## What it is not
Neither a structured course nor a library.
Several posts are about Materialize, the author's company.

## Alternatives
None named in the README.

## For you
Keep an eye on it: solid reading for a data profile who wants to understand incremental computation and the true cost of distribution.
