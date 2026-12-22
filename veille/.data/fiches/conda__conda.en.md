# conda/conda

> **A cross-platform manager of binary packages and environments**, for developers and scientists.

## The problem
Projects with incompatible dependencies, including C libraries, break one another on the same machine.
pip alone does not handle these non-Python binaries.

## What it actually does
Installs, searches and updates binary packages, whatever their language.
Creates isolated environments, using hard links where possible, so they cost little disk.
The command line (`conda/cli`) calls the plugins, the network and file gateways and the common utilities.
Package building goes through recipes and `conda build`, with publication on anaconda.org.

## How it is wired
```mermaid
flowchart TD
  main["conda main.py"] --> cli["conda cli"]
  shell["conda shell activate.py"] --> cli
  cli --> plug["conda plugins hookspec.py"]
  cli --> gate["conda gateways"]
  gate --> comm["conda common"]
  tests["tests cli env plugins"] --> cli
```

## Trying it
```bash
conda create --name ml-project pytorch
conda activate ml-project
conda list
conda deactivate
```

## Cost and gotchas
Free; installed through Miniconda, Miniforge or Anaconda Distribution. A very old version is updated in stages.
The README announces the BSD licence but GitHub does not identify it: check it, as well as the terms of the channels used.

## What it is not
It is not the Anaconda distribution, which adds hundreds of packages and its own terms.
It is not a Python-only tool.

## Alternatives
No competing manager is named in the README.

## For you
Adopt: environments with native dependencies (PyTorch, CUDA) are daily fare for a data profile, and conda isolates them cleanly.
