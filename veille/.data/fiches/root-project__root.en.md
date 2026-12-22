# root-project/root

> **C++ and Python framework for storing and analyzing scientific data, born at CERN.**

## The problem
Massive volumes of physics events do not fit in classic analysis tools.

## What it actually does
It stores data in columns and processes it in parallel with RDataFrame.
It provides histograms, fits, statistical modeling (RooFit) and TMVA.
The Cling interpreter enables interactive C++ and powers the Python bindings.
Graphics modules produce publication figures.

## How it is wired
```mermaid
flowchart TD
  CORE["core"] --> INT["interpreter/cling"]
  INT --> BIND["bindings/pyroot"]
  CORE --> TREE["tree"]
  TREE --> HIST["hist"]
  HIST --> MATH["math"]
  MATH --> RF["roofit"]
  TREE --> TMVA["tmva"]
```

## Trying it
No command documented. The README points to https://root.cern/install.

## Cost and gotchas
Free, but the whole is large and compiling from source is slow.
The API has its own learning curve.

## What it is not
Not a lightweight substitute for the Python data stack. It is mostly designed for particle physics.

## Alternatives
No alternative named in the README.

## For you
Worth watching if you deal with scientific data in ROOT format, otherwise your usual Python stack is enough.
