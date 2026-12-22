# jobbole/awesome-python-cn

> Chinese **list** of Python libraries sorted by category.

## The problem
Finding a library for a specific need in the Python ecosystem takes time.

## What it actually does
A long README classifies libraries: environments, NLP, images, web, databases, serialization.
Each entry carries a one-line description in Chinese.
`mkdocs.yml` and a Makefile allow turning it into a site.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> M["mkdocs.yml"]
  D["docs/.gitkeep"] --> M
  M --> K["Makefile"]
  L["LICENSE"] --> R
  G[".gitignore"] --> K
```

## Trying it
No documented command: you read the list.

## Cost and gotchas
Free. License to be checked. Last push in August 2022.

## What it is not
Not a comparison nor a quality ranking.
Some entries are outdated (PyCrypto, youtube-dl, among others to be checked) and some are duplicated.

## Alternatives
None named in the README.

## For you
Frozen list in Chinese: prefer a maintained list, this one brings nothing for a choice today.
