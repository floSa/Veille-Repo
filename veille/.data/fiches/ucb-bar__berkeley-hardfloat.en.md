# ucb-bar/berkeley-hardfloat

> **Parameterizable floating-point units written in Chisel for chip designers.**

## The problem
Designing a correct floating-point unit, denormals included, is long and delicate.

## What it actually does
Provides fused multiply-add, integer/floating-point conversions and conversions between precisions. The units work on a "recoded" internal format with one extra exponent bit to handle subnormals.

## How it is wired
```mermaid
flowchart TD
  RF["rawFloatFromFN.scala"] --> MA["MulAddRecFN.scala"]
  RF --> DS["DivSqrtRecFN_small.scala"]
  MA --> RA["RoundAnyRawFNToRecFN.scala"]
  DS --> RA
  RA --> FR["fNFromRecFN.scala"]
  FT["FMATester.scala"] --> MA
```

## Trying it
```bash
make
```

## Cost and gotchas
Tests require berkeley-testfloat-3. The license is not recognized by GitHub.

## What it is not
The authors warn: work in progress, possibly buggy and not optimized. It is not a software computing library.

## Alternatives
None cited in the README.

## For you
Skip unless you design accelerator hardware: it is RTL, not ML tooling.
