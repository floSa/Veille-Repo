# CollegesChat/university-information

> **Answers to a questionnaire** about real life at universities, mostly Chinese ones, for applicants.

## The problem
Institutions do not publish the details that matter day to day to students.

## What it actually does
Stores the answers in CSV, with a YAML corrections file applied on top.
Provides choice-guidance pages in `docs/`.
An external generator publishes the browsable site.
Contributions go through a questionnaire and the discussions.

## How it is wired
```mermaid
flowchart TD
  V1["data/v1.csv"] --> V2["data/v2.csv"]
  PATCH["data/v2.patches.yaml"] --> V2
  README["data/README.md"] --> V2
  V2 --> DOC["docs/README.md"]
  GUIDE["docs/choose-a-college"] --> DOC
```

## Trying it
No documented command: consult the project website.

## Cost and gotchas
Free. The data is self-reported and unverified, with school names sometimes mistyped. GitHub does not identify the license, to be read before any reuse.

## What it is not
It is not an official source nor a list of accredited schools. It may contain unaccredited institutions.

## Alternatives
No alternative named in the README.

## For you
Of no interest, unless you are looking for a corpus of Chinese questionnaire data to clean, and after checking the license.
