# yaml/go-yaml

> Go library that reads and writes YAML, taken over by the official YAML organization.

## The problem
The original `go-yaml/yaml` repository was declared unmaintained in April 2025, while many Go projects depend on it.

## What it actually does
Serializes and deserializes between YAML and Go structs, with most of YAML 1.2 and some 1.1 behaviors.
Versions v1 to v3 only receive security fixes; work happens in v4.
A `go-yaml` CLI shows the internal processing stages.

## How it is wired
```mermaid
flowchart TD
  YML["yaml.go"] --> RD["reader et scanner"]
  RD --> PRS["parser.go"]
  PRS --> CMP["composer et constructor"]
  CMP --> NODE["node.go"]
  YML --> REP["representer et serializer"]
  REP --> EMT["emitter et writer"]
  CLI["cmd/go-yaml"] --> YML
```

## Trying it
```bash
go get go.yaml.in/yaml/v4
go install go.yaml.in/yaml/v4/cmd/go-yaml@latest
```

## Cost and gotchas
You have to switch to the `go.yaml.in/yaml/v4` import path; the booleans `yes` and `on` are only recognized into a typed boolean field.

## What it is not
It is not full YAML 1.2 compliance: the 1.1 `0777` octals remain the output format.

## Alternatives
- go-yaml/yaml: the original repository, now unmaintained, to keep only for frozen existing code.

## For you
Adopt it for any Go tool reading manifests or configurations: it is the maintained continuation of the de facto standard library.
