# Ninjabrain1/Ninjabrain-Bot

> **Stronghold calculator** for Minecraft speedrunning, using Bayesian inference.

## The problem
Classic triangulation assumes perfect sightings and gets it wrong at long range.

## What it actually does
Each measured angle is treated as a noisy observation.
Bayes' theorem updates the probability of candidate chunks after each throw.
It offers an OBS overlay, an HTTP API and calibration of the standard deviation.

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml"] --> SM["src/main"]
  POM --> ST["src/test"]
  SET[".settings"] --> POM
  SM --> ST
  RD["README.md"] --> SM
```

## Trying it
No command: download the JAR from the Releases, run it, sight an eye and press `F3+C`.

## Cost and gotchas
Free, GPL-3.0. Java required.
Moving during the throw or setting too low a standard deviation gives misleading certainty.

## What it is not
The displayed certainty is a model estimate.
Check the category rules before submitting a run.

## Alternatives
None named as a repository.

## For you
Skip as a tool, even though the Bayesian method is a nice teaching example.
