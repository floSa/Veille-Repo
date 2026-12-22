# jesusprubio/up

> **Go command** that diagnoses the Internet connection protocol by protocol against public servers.

## The problem
When "the Internet doesn't work", finding out which protocol fails takes several commands.

## What it actually does
Tests each protocol against a randomly chosen public server, or a given target, repeating if asked.
A report and troubleshooting advice are produced according to the code.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.go"] --> OPT["options.go"]
  OPT --> PROTO["protocol.go"]
  PROTO --> SRV["servers.go"]
  SRV --> PROBE["probe.go"]
  PROBE --> REP["report.go"]
  REP --> GUIDE["guide.go"]
```

## Trying it
```bash
go install -ldflags="-s -w" -v github.com/jesusprubio/up@latest
up
up -p http -c 3
up -p http -tg example.com
```

## Cost and gotchas
Free. `latest` installs the development version; prefer a binary from the releases.

## What it is not
Not continuous monitoring nor a throughput measurement tool.

## Alternatives
- None cited in the README.

## For you
Skip: small network utility that ping and curl cover for your everyday needs.
