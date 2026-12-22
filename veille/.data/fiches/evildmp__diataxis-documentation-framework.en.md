# evildmp/diataxis-documentation-framework

> **A method for organising documentation around its readers' needs.**

## The problem
Documentation mixes learning, recipe, reference and explanation.
The reader does not find what they are looking for.

## What it actually does
Describes four forms: tutorial, how-to guide, reference, explanation.
Treats content, architecture and form starting from user needs.
The repository is the diataxis.fr site, built with Sphinx and published on Read the Docs.
Translations are synchronised through Transifex.

## How it is wired
```mermaid
flowchart TD
  I["source/index.rst"] --> T["source/tutorials.rst"]
  I --> H["source/how-to-guides.rst"]
  I --> R["source/reference.rst"]
  I --> E["source/explanation.rst"]
  C["source/conf.py"] --> P[".readthedocs.yaml"]
  I --> C
  X["translation/fr"] --> C
```

## Trying it
No documented command. Read it at https://diataxis.fr.

## Cost and gotchas
Free. Content under CC-BY-SA 4.0: share alike if you reuse it.

## What it is not
It is neither a documentation generator nor a tool to install.
The method writes nothing for you.

## Alternatives
None named in the README.

## For you
Adopt it to document your pipelines and models, as the four-form grid applies with no installation.
