# CopticScriptorium/corpora

> **Annotated Coptic corpora** in several formats, for linguists and natural language processing.

## The problem
Coptic has little annotated data usable by analysis tools.

## What it actually does
Publishes texts in CoNLL-U, relANNIS, PAULA XML, TEI and TreeTagger SGML: segmentation, tagging, dependencies, entities and Wikipedia links. Quality is marked `automatic`, `checked` or `gold` and aggregated in meta.json.

## How it is wired
```mermaid
flowchart TD
  SMARK["sahidica.mark"] --> TT["dossier TT"]
  AP["apophthegmata.patrum"] --> TT
  TT --> CONLLU["CONLLU"]
  TT --> TEI["TEI"]
  TT --> META["meta.json"]
  SMARK --> CT["coptic-treebank"]
```

## Trying it
No command documented; browse at data.copticscriptorium.org.

## Cost and gotchas
Free. There are duplicates (treebank, biblical books, parallel witnesses marked `redundant="yes"`): filter before the train/test split. Corpus metadata is only in PAULA and relANNIS.

## What it is not
It is not a fully validated corpus: a large part is annotated automatically. No licence recognised by GitHub.

## Alternatives
No alternative named in the README.

## For you
Watch if you do NLP on low-resource languages: explicit quality levels, but the licence needs clarifying.
