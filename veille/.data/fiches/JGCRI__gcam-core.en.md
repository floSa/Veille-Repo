# JGCRI/gcam-core

> **An integrated model** of energy, water, land, economy and climate for foresight researchers.

## The problem
Studying the effect of a climate policy requires linking energy, agriculture, water and the economy. Separate models ignore their feedbacks.

## What it actually does
A recursive dynamic model led by the JGCRI of the PNNL laboratory. It runs a configured scenario, solves the markets across sectors and projects supply, demand, land use, emissions and climate effects, from 1990 to 2100.

## How it is wired
```mermaid
flowchart TD
  main["main.cpp"] --> scen["scenario.cpp"]
  scen --> world["world.cpp"]
  sect["sector.cpp"] --> market["marketplace.cpp"]
  solver["solver_factory.cpp"] --> market
  sect --> land["land_allocator.cpp"]
  sect --> climate["hector_model.cpp"]
```

## Trying it
No documented commands in the README, which points to the "Getting Started with GCAM" guide.

## Cost and gotchas
A C++ model to compile and configure. Getting started requires knowledge of energy economics.

## What it is not
It is not a detailed physical climate model nor a forecast: results depend on the scenario assumptions.

## Alternatives
None named in the README.

## For you
Skip it unless you have a climate or energy assignment: this is economic modeling, not machine learning.
