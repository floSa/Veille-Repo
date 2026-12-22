# dfinity/ic-hs

> Haskell **reference implementation** of the Internet Computer, for testing canisters and replicas.

## The problem
Checking conformance to the interface specification requires a model and a test suite.

## What it actually does
`ic-ref` serves a local simulation, `ic-ref-test` runs the conformance tests.
`ic-ref-run` executes scenarios without a network, `ic-request-id` computes request identifiers.

## How it is wired
```mermaid
flowchart TD
  B["bin/ic-ref.hs"] --> H["Ref/HTTP.hs"]
  H --> R["IC/Ref.hs"]
  R --> I["Canister/Imp.hs"]
  I --> W["Wasm/Winter.hs"]
  R --> C["Certificate/Validate.hs"]
  T["bin/ic-ref-test.hs"] --> U["universal-canister"]
```

## Trying it
```bash
cabal run ic-ref-test
nix run -f . -c ic-ref
```

## Cost and gotchas
Nix advised, without a public cache: compilation is on you.

## What it is not
Not a production replica; archived repository.

## Alternatives
Not documented.

## For you
Skip it: an archived blockchain tool, outside your field.
