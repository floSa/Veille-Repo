# ryukzak/wrench

> **Educational simulator and assembler** with several architectures, for computer architecture courses.

## The problem
Comparing processor paradigms usually requires a different toolchain for each ISA.

## What it actually does
A single tool for six simplified ISAs (accumulator, stack, RISC, CISC, VLIW, Wasm).
Configuration and assertions in YAML, execution and memory statistics.
`wrench-fmt` formats, `wrench-serv` grades assignments, `variants.py` generates unique exercises.

## How it is wired
```mermaid
flowchart TD
  CAB["wrench.cabal"] --> SW["src/wrench"]
  SS["src/wrench-serv"] --> SW
  EX["example/"] --> SW
  SW --> TG["test/golden"]
  VAR["script/variants.py"] --> EX
```

## Trying it
```bash
docker run -it --rm ryukzak/wrench:latest wrench --help
stack build
```

## Cost and gotchas
Without Docker, install Haskell Stack or grab a binary.
The online service publishes usage statistics via PostHog.

## What it is not
None of the ISAs is real hardware.
Not suited to compiler work or hardware debugging.

## Alternatives
Not documented.

## For you
Skip for professional use: useful for teaching or for reviewing architecture, not for data work.
