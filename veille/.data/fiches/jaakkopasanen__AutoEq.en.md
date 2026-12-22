# jaakkopasanen/AutoEq

> **Headphone equalization computation** from measurements, for listeners and audio developers.

## The problem
Correcting a headphone's response requires measurements, a target curve and a filter computation.

## What it actually does
The library optimizes parametric and convolution equalizers from measurements and targets.
It ships measurements from several sources and precomputed results.
An autoeq.app web application exports the settings for various equalizers.

## How it is wired
```mermaid
flowchart TD
  CR["dbtools/crawler.py"] --> ME["measurements"]
  ME --> MN["autoeq/__main__.py"]
  TG["targets"] --> MN
  MN --> BA["autoeq/batch_processing.py"]
  BA --> RE["results"]
  ME --> CD["dbtools/create_webapp_data.py"]
  CD --> API["webapp/main.py"]
```

## Trying it
```bash
git clone https://github.com/jaakkopasanen/AutoEq.git
cd AutoEq
python -m venv venv
. venv/bin/activate
python -m pip install -U -e .
python -m autoeq --help
```

## Cost and gotchas
Free. `libsndfile` may be necessary and the equalization is applied with a third-party application.

## What it is not
It does not process sound in real time.
A headphone not measured by the sources remains absent.

## Alternatives
No alternative named in the README.

## For you
Skip on the professional side: a good example of filter optimization, but the audio domain remains outside your scope.
