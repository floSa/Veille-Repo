# gunnarmorling/1brc

> **Closed Java challenge: aggregate one billion rows as fast as possible.**

## The problem
It is hard to know how far an aggregation on a large text file can be optimised without real comparisons.

## What it actually does
Generates a file of weather measurements, then compares programs computing min, mean and max per station. Each participant supplies a class and a script; the results and techniques (SIMD, GC, native binaries) are published.

## How it is wired
```mermaid
flowchart TD
  gen["create_measurements.sh"] --> java["CreateMeasurements.java"]
  eval["evaluate.sh"] --> run["calculate_average_*.sh"]
  run --> sub["CalculateAverage_*.java"]
  test["test.sh"] --> run
  test --> samples["samples"]
```

## Trying it
```bash
./mvnw clean verify
./create_measurements.sh 1000000000
```

## Cost and gotchas
Java 21 and about 12 GB of disk. The timings come from a server with 128 GB of RAM: they do not transfer as is. Contest closed since January 2024.

## What it is not
Not a library, and not a rigorous benchmark: variations of 3 % announced.

## Alternatives
No alternative named in the README; the Show & Tell section lists other languages and databases.

## For you
Good learning ground for comparing aggregation engines on the same dataset, to read for the ideas more than for the code.
