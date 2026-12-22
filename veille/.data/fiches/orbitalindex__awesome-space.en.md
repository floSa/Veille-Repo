# orbitalindex/awesome-space

> **List of space resources** (code, APIs, data) for the curious, engineers and analysts.

## The problem
Space data and tools are scattered across agencies, projects and websites.

## What it actually does
Catalogues astronomy APIs, software, Earth observation data, exoplanets, launches and orbits.
Also covers satellite hardware and software.
An Astro site turns it into a searchable directory.

## How it is wired
```mermaid
flowchart TD
  B["bin/reformat.rb"] --> A["README.md"]
  A --> D["source.ts"]
  D --> E["parse.ts"]
  E --> F["directory.ts"]
  F --> G["search.ts"]
  F --> H["pages/index.astro"]
```

## Trying it
No documented command: browse the README.

## Cost and gotchas
The list is free; some services cited are paid or limited (STK, restricted free tiers). No licence declared.

## What it is not
Not a dataset or a library: only links.
The quality and freshness of each entry are not guaranteed.

## Alternatives
Awesome Space Autonomy: cited in the list, more focused on spacecraft autonomy.

## For you
Worth consulting for a remote sensing or orbital data project: it points to archives and models such as Moonshine; otherwise, nothing to install.
