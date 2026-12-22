# r-three/common-pile

> **Preparation code** for an openly licensed training corpus, for those who train LLMs.

## The problem
Pretraining corpora often mix texts with uncertain rights.
Redoing collection and cleaning source by source takes a long time.

## What it actually does
One folder per source in `sources/` downloads and converts to the Dolma format.
The `common_pile` package provides collection, writing and license handling.
`filtering/` tags, deduplicates and mixes the data, before tokenizer training.
The data and models are on Hugging Face.

## How it is wired
```mermaid
flowchart TD
  A["sources/gutenberg, wiki, arxiv"] --> B["common_pile/write.py"]
  C["common_pile/scrape.py"] --> A
  D["common_pile/licenses.py"] --> B
  B --> E["filtering/custom_taggers"]
  E --> F["global_dedupe.json"]
  F --> G["filtering/mixer_configs"]
  G --> H["tokenizer/train.py"]
```

## Trying it
```bash
pip install -r requirements.txt
pip install -e .
```

## Cost and gotchas
Free, but replaying the collection requires a lot of disk and compute (volumes not documented).
Pandoc may have to be installed by hand.

## What it is not
It is not the corpus itself: that is on Hugging Face.
The MIT license covers the code, not the texts, which have their own licenses.

## Alternatives
None named in the README.

## For you
Watch: a concrete example of a rights-clean data pipeline for training an LLM, reusable piece by piece.
