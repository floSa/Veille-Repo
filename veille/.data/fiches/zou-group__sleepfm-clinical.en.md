# zou-group/sleepfm-clinical

> **Foundation model** on polysomnography, for researchers in health and physiological signals.

## The problem
Sleep recordings are rich but heterogeneous, and little used to predict diseases.

## What it actually does
Converts EDF files to hdf5, pretrains with contrastive learning, generates embeddings then fine-tunes sleep stage classification or a CoxPH risk model. Base and fine-tuned weights are provided. The paper appeared in Nature Medicine.

## How it is wired
```mermaid
flowchart TD
  PP["preprocessing.py"] --> DS["models/dataset.py"]
  DS --> PT["pretrain.py"]
  PT --> CB["model_base/best.pt"]
  CB --> GE["generate_embeddings.py"]
  GE --> FS["finetune_sleep_staging.py"]
  GE --> FD["finetune_diagnosis_coxph.py"]
  FS --> EV["evaluate_sleep_staging.py"]
```

## Trying it
```bash
git clone https://github.com/zou-group/sleepfm-clinical.git
cd sleepfm-clinical
conda env create -f env.yml
conda activate sleepfm_env
```

## Cost and gotchas
GPU (A40, A100 or RTX 2080 Ti by reducing the batch), 32 GB of RAM, Python 3.10. MESA data must be downloaded yourself; the demo results do not reproduce the paper.

## What it is not
It is not a medical device or a ready-to-install package. For disease prediction, you need your own data and loaders.

## Alternatives
No hosted one cited; the README compares with the U-Sleep and YASA models without repository links.

## For you
Worth watching: a good textbook case of a foundation model on multimodal signals, to test only after checking the license.
