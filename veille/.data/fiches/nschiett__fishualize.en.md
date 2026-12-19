# nschiett/fishualize

> R package of fish-inspired color palettes, for ggplot2 and base graphics.

## The problem
Default palettes are dull; you want natural, coherent colors usable in continuous or discrete form.

## What it actually does
One palette per species, defined by five dominant colors. `fish()` generates a palette for base graphics; `scale_color_fish()` and `scale_fill_fish_d()` are for ggplot2. `add_fishape()` adds fish silhouettes. The examples use rfishbase and world maps.

## How it is wired
```mermaid
flowchart LR
    A["fish_palettes : liste d'espèces"] --> B["fish : palette"]
    B --> C["Graphiques de base R"]
    A --> D["scale_color_fish et scale_fill_fish"]
    D --> E["ggplot2"]
    F["add_fishape"] --> E
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
```r
install.packages("fishualize")
library(fishualize)
pal <- fish(256, option = "Trimma_lantana")
image(volcano, col = pal)
```

## Cost and gotchas
Free, requires R. Last push in April 2024 and no license declared in the catalog.

## What it is not
Not a Python library nor a complete visualization tool: only color scales and silhouettes for R.

## Alternatives
The `harrypotter` package, whose structure inspired this one (cited in the credits).

## For you
Ignore: only useful if you plot in R for fun; with no declared license, of little interest for a data, AI or MLOps profile in Python.
