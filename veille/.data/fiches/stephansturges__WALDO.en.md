# stephansturges/WALDO

> **YOLOv8 object detector** for aerial imagery, from low drone to satellite.

## The problem
General-purpose models poorly detect vehicles, people or buildings seen from above.

## What it actually does
Weights trained on synthetic data detect twelve classes (light vehicles, people, buildings, poles, boats, etc.).
Example code annotates with Supervision. Weights are on Hugging Face; more accurate variants are sold on Gumroad.

## How it is wired
Simplified diagram based on the fiche; the supplied diagram describes old V7 variants.
```mermaid
flowchart TD
  HF["Hugging Face : poids"] --> M["modèle YOLOv8"]
  I["images et vidéos"] --> M
  M --> S["Supervision"]
  S --> O["sorties annotées"]
  P["scripts playground"] --> M
```

## Trying it
No documented command; the example code is in the repository.

## Cost and gotchas
The README says MIT, but the catalogue sees no license, and YOLOv8 has its own terms: check.
Aerial images are often processed with sliding windows, which is compute-intensive.

## What it is not
The dataset is not published, and the higher classes are less well trained.
No metric is given.

## Alternatives
Not documented: the README names no competitor.

## For you
Watch as a starting point for pre-annotation or aerial fine-tuning, but evaluate on your own images given the lack of metrics.
