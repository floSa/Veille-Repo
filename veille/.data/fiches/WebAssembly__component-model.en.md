# WebAssembly/component-model

> **Specification** of the WebAssembly Component Model, for tool and runtime authors.

## The problem
WebAssembly modules written in different languages do not easily exchange rich types.

## What it actually does
The repository brings together goals, WIT, text and binary formats, canonical ABI, linking and concurrency.
`definitions.py` serves as an executable reference, with a WAST test suite.
Version 0.2.0 introduces the model, 0.3.0 native concurrency, 0.3.1 the `map` type.

## How it is wired
```mermaid
flowchart TD
  goals["design/high-level"] --> exp["Explainer.md"]
  exp --> wit["WIT.md"]
  exp --> abi["CanonicalABI.md"]
  abi --> conc["Concurrency.md"]
  abi --> ref["definitions.py"]
  abi --> tests["test/"]
```

## Trying it
No command documented.

## Cost and gotchas
Free. The standard ships in stages with WASI; formal specification and reference interpreter still to come.

## What it is not
It is neither a runtime nor a compiler.
To learn how to use it, see the separate user documentation.

## Alternatives
No alternative named in the README.

## For you
Follow from a distance: it may matter for running isolated plugins in AI, but you have nothing to install today.
