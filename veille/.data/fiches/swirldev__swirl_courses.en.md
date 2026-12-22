# swirldev/swirl_courses

> **Interactive R and statistics courses** to follow in the console with the swirl package.

## The problem
Learning R by reading alone does not train you to type the code.

## What it actually does
Courses on R programming, data cleaning, regression and statistical inference.
Each lesson combines `lesson.yaml`, `initLesson.R` and `customTests.R`, listed in a `MANIFEST`.
A guide helps you write your own courses.

## How it is wired
```mermaid
flowchart TD
  MAN["MANIFEST"] --> YAML["lesson.yaml"]
  YAML --> TEST["customTests.R"]
  RP["R_Programming"] --> EDA["Exploratory_Data_Analysis"]
  EDA --> SI["Statistical_Inference"]
  SI --> RM["Regression_Models"]
  WSC["Writing_swirl_Courses"] --> YAML
```

## Trying it
```
install.packages("swirl")
library(swirl)
install_course("R Programming")
swirl()
```

## Cost and gotchas
Free, but you need R. Course names are case-sensitive.
No push since January 2024, 210 open issues.

## What it is not
Not a machine learning course; some modules are still in development.

## Alternatives
None named in the README.

## For you
Useful for getting started in R; no interest if you work in Python or already master basic statistics.
