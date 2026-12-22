# newrelic/newrelic-ruby-agent

> **The New Relic agent that monitors the performance of Ruby applications.**

## The problem
Without instrumentation, slowdowns in a Ruby application in production remain hard to locate.

## What it actually does
Installs as a gem or Rails plugin and instruments frameworks and libraries.
Configured through `newrelic.yml`.
Adds tracing via `infinite_tracing`.
Also lets you send business data.

## How it is wired
```mermaid
flowchart TD
  E["lib/newrelic_rpm.rb"] --> A["lib/new_relic/agent.rb"]
  A --> I["lib/new_relic instrumentations"]
  C["newrelic.yml"] --> A
  T["infinite_tracing/lib"] --> A
  MV["test/multiverse"] --> I
```

## Trying it
```bash
gem install newrelic_rpm
```

## Cost and gotchas
Requires Ruby and a New Relic account; data goes to the vendor and usage may be billed.
Scrub logs of any personal data before sharing them.

## What it is not
It is not a standalone observability tool, nor an agent for Python.

## Alternatives
None named in the README.

## For you
Skip it, since your data services are rarely in Ruby.
