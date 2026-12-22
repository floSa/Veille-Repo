# Friedrich-M/UniMate

> **Research model** that animates 3D skeletons of arbitrary topology from text.

## The problem
Animation models are tied to a given skeleton, often human.

## What it actually does
Generates motion by flow matching from a rigged asset and a sentence, without retraining.
Also does pose interpolation, joint-level editing and motion chaining.
Provides the UniML3D dataset (13,769 clips) and training code with Accelerate.

## How it is wired
```mermaid
flowchart TD
  RP["rig_preprocess"] --> DS["unimate/dataset"]
  JA["joint_annotation LLM"] --> DS
  DS --> TR["training"]
  MOD["models"] --> TR
  CFG["configs JSON"] --> TR
  TR --> INF["inference"]
  INF --> AN["run_animate_motion.sh"]
```

## Trying it
```bash
conda create -n unimate python=3.10 -y
conda activate unimate
pip install "setuptools<81"
pip install -r requirements.txt --no-build-isolation
```

## Cost and gotchas
Full dataset of about 88 GB. The Truebones animals are paid and not redistributed. Animating your own asset requires annotation by an LLM.

## What it is not
It is not reliable on everything: the README says many motions and skeletons fail.
The Objaverse data contains defective clips.

## Alternatives
None named in the README.

## For you
Worth watching as a well-crafted example of flow matching on skeleton graphs, more than as a tool.
