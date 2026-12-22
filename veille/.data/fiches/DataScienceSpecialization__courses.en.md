# DataScienceSpecialization/courses

> Course materials for the Johns Hopkins Data Science specialisation on Coursera.

## The problem
Finding the course materials outside the platform.

## What it actually does
One folder per course, nine in total, with lessons as `index.Rmd`, `index.md` and `index.html`.
The slides are generated via makefiles and shared JavaScript libraries.

## How it is wired
```mermaid
flowchart TD
  C1["01_DataScientistToolbox"] --> C2["02_RProgramming"]
  C2 --> C3["03_GettingData"]
  C3 --> C4["04_ExploratoryAnalysis"]
  C4 --> C8["08_PracticalMachineLearning"]
  C8 --> C9["09_DevelopingDataProducts"]
  MK["makefile et makepdf.js"] --> LB["libraries"]
```

## Trying it
No documented command.

## Cost and gotchas
Free to read, but no licence declared: reuse is not authorised by default. Last push in 2021.

## What it is not
Not an up-to-date course: the README announces materials in development, frozen for years.
Not access to the Coursera certification.

## Alternatives
No alternative named in the README.

## For you
Skip it: old R basics, which your level probably exceeds.
