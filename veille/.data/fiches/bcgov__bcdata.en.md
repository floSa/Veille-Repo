# bcgov/bcdata

> **R package** to search and retrieve data from the British Columbia catalogue.

## The problem
Downloading open data by hand, including geographic layers, is slow.

## What it actually does
Search, facets, record view and reading of most file types.
WFS spatial queries with dplyr verbs translated into CQL, executed at collection time.
Optional `BCDC_KEY` key for authorized publishers.

## How it is wired
```mermaid
flowchart TD
S["bcdc_search.R"] --> G["get_data.R"]
G --> W["bcdc-web-services.R"]
W --> F["utils-filter.R"]
F --> C["cql-translator.R"]
C --> CO["utils-collect.R"]
```

## Trying it
```bash
Rscript -e 'install.packages("bcdata")'
```

## Cost and gotchas
R required.
A zip containing several files or an unsupported format makes the read fail.

## What it is not
Covers only the British Columbia catalogue.
Not a Python package.

## Alternatives
None named in the README.

## For you
Skip unless you work with Canadian data in R; the dplyr-to-CQL translation remains an interesting design idea.
