# mne-tools/mne-python

> **MEG and EEG brain signal analysis in Python**, for neuroscience researchers.

## The problem
Neurophysiological recordings come in various formats and require specialized cleaning.

## What it actually does
Reads data, handles sensors, preprocesses and visualizes.
Estimates sources, does time-frequency and connectivity analysis, statistics and machine learning.

## How it is wired
```mermaid
flowchart TD
  DS["mne/datasets"] --> IO["mne/io"]
  IO --> CH["mne/channels"]
  CH --> PP["mne/preprocessing"]
  PP --> VZ["mne/viz"]
  TU["tutorials/preprocessing"] --> PP
```

## Trying it
```bash
pip install --upgrade mne
```

## Cost and gotchas
Free; Python 3.11 or later, NumPy 2.1, SciPy 1.14. The minimal installation does not bring all optional dependencies.

## What it is not
Neither a medical device nor acquisition software. Requires some knowledge of neurophysiology.

## Alternatives
None named in the README.

## For you
A reference to pull out if a project involves EEG or MEG; outside brain signals, of no use.
