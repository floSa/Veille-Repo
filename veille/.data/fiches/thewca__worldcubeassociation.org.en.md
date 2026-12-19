# thewca/worldcubeassociation.org

> Full source code of the World Cube Association website, for contributors and the curious about how it works.

## The problem
A worldwide sports federation (speedcubing) has to manage its competitions and results on a single site.

## What it actually does
This is the code that runs worldcubeassociation.org. The README describes neither the stack nor the architecture: it points to guides (running locally, unofficial API, OAuth) and sets a policy on LLM use in contributions (disclosure required, PR rejected if poorly understood).

## How it is wired

```mermaid
flowchart TD
  A["Site WCA"] --> B["Guide: lancement local"]
  A --> C["API non officielle"]
  A --> D["OAuth, écriture"]
  A --> E["Guide de contribution"]
```

Simplified diagram based on the sheet, no diagram provided.

## Trying it
No command documented in the README: it points to the "Running the website locally" guide.

## Cost and gotchas
Free. 784 open issues: a living project but a heavy one. Installation details are outside the README.

## What it is not
Neither a reusable library nor a general-purpose tool. The unofficial API mentioned is not maintained by the site's team.

## Alternatives
No alternative named.

## For you
Ignore: very specific community site; only the LLM policy for contributors may inspire a project.
