# caarlos0/env

> **Go library** that fills a struct from environment variables.

## The problem
Reading and converting each environment variable by hand produces repetitive code and forgotten required values.

## What it actually does
Reads struct tags (`env`, `envDefault`, `envPrefix`) and converts values with `Parse` or `ParseAs`. Handles required fields, reading from a file, expansion, unsetting after use and custom parsers. Considered feature-complete by the author.

## How it is wired
```mermaid
flowchart TD
  ENV["Variables d'environnement"] --> TM["env_tomap.go"]
  TM --> EN["env.go"]
  EN --> ER["error.go"]
  EN --> S["Structure de configuration"]
  ET["env_test.go"] --> EN
```

## Trying it
```bash
go get github.com/caarlos0/env/v11
```

## Cost and gotchas
Free, requires Go. Unexported fields are ignored. A variable that is set but empty falls back to `envDefault`, including with `required` or `notEmpty`.

## What it is not
It is not a multi-source configuration manager nor a secrets vault. No more new features expected.

## Alternatives
None named in the README; envdoc is a companion documentation tool.

## For you
Irrelevant in Python, where pydantic-settings plays this role; worth remembering only if you write a service in Go.
