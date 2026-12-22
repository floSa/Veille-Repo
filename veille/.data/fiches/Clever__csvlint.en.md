# Clever/csvlint

> **Command-line checker of a CSV's conformance to RFC 4180.**

## The problem
A malformed CSV breaks a pipeline far from its source.
The error is hard to locate.

## What it actually does
Reports errors by record number: quotes, number of fields.
Configurable delimiter and a `lazyquotes` option.
Distinct exit codes for valid, unreadable or non-conforming. Also usable as a Go library.

## How it is wired
```mermaid
flowchart TD
  MAIN["cmd/csvlint/main.go"] --> LINT["linter.go"]
  TEST["linter_test.go"] --> LINT
  DATA["test_data"] --> TEST
  CI[".circleci/config.yml"] --> MK["Makefile"]
  MK --> MAIN
```

## Trying it
```bash
go get github.com/Clever/csvlint/cmd/csvlint
csvlint --lazyquotes bad_quote.csv
csvlint --delimiter='\t' mult_long_columns_tabs.csv
```

## Cost and gotchas
Free, binaries available in releases. The file must have a header; `lazyquotes` can validate a file that will be misread.

## What it is not
It is not schema or type validation.
Changing the settings no longer guarantees RFC conformance.

## Alternatives
None cited in the README.

## For you
Watch as a simple check at the entry of a pipeline or in CI; it does not replace content validation.
