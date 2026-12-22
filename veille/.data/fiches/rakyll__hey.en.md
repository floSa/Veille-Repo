# rakyll/hey

> **Small HTTP load generator** on the command line, for developers testing a web application.

## The problem
Without a tool, you don't know how a service holds up under concurrent requests. Writing a homemade load script is tedious.

## What it actually does
Sends a number or a duration of requests with a chosen concurrency level and optional rate limit, then prints statistics, or CSV. Handles HTTP/2, headers, request body, basic authentication and proxy.

## How it is wired
```mermaid
flowchart TD
  H["hey.go lit les options"] --> R["requester.go workers"]
  R --> NO["now_other.go"]
  R --> NW["now_windows.go"]
  R --> RP["report.go statistiques"]
  RP --> PR["print.go affichage"]
```

## Trying it
```bash
brew install hey
hey -n 1000 -c 100 https://google.com
hey -z 30s https://google.com
```

## Cost and gotchas
Free. The total number of requests must be at least equal to the concurrency, and `-z` makes `-n` ignored. Only test services you are allowed to load.

## What it is not
Not a tool for multi-step scenarios or distributed testing. The only documented alternative output is CSV.

## Alternatives
- tarekziade/boom: the Python tool hey is inspired by and whose name it first carried.

## For you
Adopt it to quickly measure how an inference API holds up, because a single command gives throughput and latencies.
