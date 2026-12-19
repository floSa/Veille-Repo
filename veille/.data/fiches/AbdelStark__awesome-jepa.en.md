# AbdelStark/awesome-jepa

> Annotated list of papers, models, code and courses on LeCun's JEPA predictive architectures.

## The problem
The literature on JEPA and world models is scattered across dozens of papers, repositories and weights.

## What it actually does
Organized by section: foundations, Meta architectures (I-JEPA, V-JEPA, V-JEPA 2), theory (LeJEPA, SIGReg), variants by domain (audio, 3D, time series, medical imaging), planning and robotics. Adds weights, code, datasets, benchmarks, talks and courses. Links were checked in June 2026.

## How it is wired
```mermaid
flowchart LR
    A["Fondations"] --> B["Architectures de base"]
    B --> C["Théorie et recettes"]
    B --> D["Variantes par domaine"]
    B --> E["Modèles du monde et planification"]
    B --> F["Modèles, code, jeux de données"]
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
No documented command: it is a list to read. It points for example to facebookresearch/vjepa2 and the I-JEPA checkpoints on Hugging Face.

## Cost and gotchas
Free, nothing to install. The models and code it cites have their own licenses and GPU requirements. No license is declared for the list itself.

## What it is not
Not a tutorial or a library: only references. Last push in June 2026, so the list ages quickly.

## Alternatives
No alternative named in the README.

## For you
Worth adopting: a sourced entry point to JEPA world models, useful for AI watch, even without a declared license.
