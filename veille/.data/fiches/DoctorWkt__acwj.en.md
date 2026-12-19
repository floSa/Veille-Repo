# DoctorWkt/acwj

> A 64-step journal on writing a C compiler that compiles itself, for the curious.

## The problem
Compiler theory stays abstract without running code. A practical, step-by-step thread is missing.

## What it actually does
Each part (0 to 64) adds a feature to the compiler: scanner, parser, variables, functions, structures, preprocessor, constant folding. The last parts add a QBE backend and then a 6809 backend. The author stopped this project to write a new language, alic.

## How it is wired
```mermaid
flowchart TD
  A["C source"] --> B["main.c (pilote)"]
  B --> C["Scanner"]
  C --> D["Parser"]
  D --> E["Génération de code"]
  E --> F["QBE ou cg_arm.c"]
  F --> G["Assembleur et éditeur de liens"]
```

## Trying it
```bash
# Aucune commande documentée dans le README : lire les parties une à une
# (dossiers numérotés, p. ex. 63_QBE).
```

## Cost and gotchas
Free, no key. A C compiler is needed and, for part 63, the QBE tool. The code is GPL3, the texts CC BY-NC-SA 4.0 (non-commercial use).

## What it is not
Not a production-usable compiler: it handles a subset of C. The repository is no longer developed by its author. Each folder is a successive version, not a single project.

## Alternatives
No alternative named in the README (Nils M Holm's SubC is cited as a source of ideas).

## For you
Keep an eye on it: useful if you want to understand what a compiler does, with no direct link to data or MLOps.
