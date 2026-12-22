# v2fly/domain-list-community

> **Categorised domain lists for V2Ray routing rules**, maintained by the community.

## The problem
Hand-writing the rules that route or block thousands of domains is unmanageable.

## What it actually does
Each file in `data/` is a list (domain, full, keyword, regexp, include, attributes).
`main.go` resolves, deduplicates and compiles them into `dlc.dat`.
The releases also publish a YAML version.

## How it is wired
```mermaid
flowchart TD
  DATA["data/"] --> MAIN["main.go"]
  MAIN --> DLC["internal/dlc/dlc.go"]
  DLC --> DAT["dlc.dat"]
  DAT --> DUMP["cmd/datdump/main.go"]
  TEST["main_test.go"] --> MAIN
```

## Trying it
```bash
git clone https://github.com/v2fly/domain-list-community.git
cd domain-list-community
go mod download
go run ./
```

## Cost and gotchas
Free; Go and git to generate it yourself.
The file format cannot be copied as is into the V2Ray configuration.

## What it is not
It is neither a proxy nor a blocker.
The project states that it recommends neither blocking nor going through a proxy.

## Alternatives
No alternative named in the README.

## For you
Skip: only useful for configuring a proxy; categorised domain lists are rarely of use in data work.
