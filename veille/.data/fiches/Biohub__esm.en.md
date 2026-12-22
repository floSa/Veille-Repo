# Biohub/esm

> **Protein language models** and structure prediction, for computational biology researchers.

## The problem
Predicting protein structure and function or designing binders is expensive in experimentation.

## What it actually does
ESMC produces sequence representations; ESMFold2 predicts all-atom structures, with DNA and ligands.
Sparse autoencoders make the representations interpretable.
Local execution via Hugging Face or remote via the Biohub API, with batch processing.
The comparison with AlphaFold3 comes from the authors.

## How it is wired
```mermaid
flowchart TD
  tok["esm/tokenization"] --> esmc["esmc/model.py"]
  lay["esm/layers"] --> esmc
  esmc --> fold["esmfold2/model.py"]
  hub["hub.py / pretrained.py"] --> esmc
  sdk["esm/sdk/forge.py"] --> esm3["esm3.py"]
  cb["cookbook/tutorials"] --> sdk
```

## Trying it
```bash
pip install esm
pip install esm --index-url https://download.pytorch.org/whl/cpu --extra-index-url https://pypi.org/simple
```

## Cost and gotchas
About 5.6 GB installed; the examples target CUDA with a 6-billion-parameter model.
The remote API requires a token; guardrails filter pathogens and a usage policy applies.

## What it is not
Not experimental proof: predictions still have to be validated.
The license is not recognized by GitHub: read it before commercial use.

## Alternatives
- Hugging Face Transformers: the same models in a familiar ecosystem, for experimenting and comparing.

## For you
Worth watching, and worth trying if you touch biology: it is a concrete case of inference, interpretability and batch serving.
