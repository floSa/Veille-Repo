# karthik/wesanderson

> **R colour palettes** inspired by Wes Anderson films, for charts.

## The problem
Default palettes produce dull, interchangeable charts.

## What it actually does
Provides `wes_palette` and palettes named after films.
Offers a continuous mode for gradients.
Used with ggplot2 via `scale_fill_manual` or `scale_fill_gradientn`.

## How it is wired
```mermaid
flowchart TD
  A["R/colors.R"] --> B["R/wesanderson.R"]
  C["R/globals.R"] --> B
  B --> E["man/wes_palette.Rd"]
  D["data/heatmap.rda"] --> H["README.Rmd"]
  B --> H
```

## Trying it
```r
install.packages("wesanderson")
library("wesanderson")
names(wes_palettes)
```

## Cost and gotchas
Free; licence to be checked. The discrete palettes are short.

## What it is not
Not a Python library.
The README documents no accessibility guarantee for colour-blind readers.

## Alternatives
No alternative named in the README.

## For you
Skip: purely aesthetic and in R; for readable figures, prefer palettes validated for colour blindness.
