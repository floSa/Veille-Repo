# yaml/yaml-test-suite

> Official test case set to verify that a YAML parser reads and writes correctly.

## The problem
Each YAML library interprets the specification in its own way, with subtle bugs on edge cases.

## What it actually does
Each case is a `src/*.yaml` file: input, canonical output, equivalent JSON, event stream, expected error. Scripts in `bin/` convert them into data directories or TestML, via the Makefile. Published releases come from the `data` branch. More than fifteen parsers use it (libyaml, rapidyaml, SnakeYAML Engine, etc.).

## How it is wired

```mermaid
flowchart TD
  A["src/*.yaml"] --> B["bin/yaml-to-test"]
  B --> C["bin/suite-to-data"]
  B --> D["bin/suite-to-testml"]
  C --> E["bin/run-all-parsers"]
  F["Makefile"] --> C
```

## Trying it
```bash
git clone https://github.com/yaml/yaml-test-suite -b data-YYYY-MM-DD
make data
make data-update
make testml
```

## Cost and gotchas
Free, MIT license. Do not use the `data` branch directly: it contains unpublished commits and is force-rewritten. Take a release.

## What it is not
Not a YAML parser: it is a test set for validating one.

## Alternatives
No alternative named.

## For you
Watch: useful if you write or audit a tool that reads YAML (MLOps configs), with no immediate need.
