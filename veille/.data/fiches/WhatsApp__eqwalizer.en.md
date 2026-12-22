# WhatsApp/eqwalizer

> Type checker for Erlang, now integrated into Erlang Language Platform.

## The problem
Erlang is dynamic: type errors slip through until runtime.

## What it actually does
Checks a module or the whole project from type specifications, via `elp eqwalize`.
Works with rebar3 or with a `project.json` file.
The core is written in Scala.

## How it is wired
```mermaid
flowchart TD
  RB["eqwalizer_support/rebar.config"] --> ESUP["eqwalizer.erl"]
  ESUP --> SPECS["eqwalizer_specs.erl"]
  BS["build.sbt"] --> SRC["eqwalizer/src"]
  SPECS --> SRC
  SRC --> REF["docs/reference"]
```

## Trying it
```bash
elp eqwalize-all
elp eqwalize-all --project project.json
```

## Cost and gotchas
OTP 26 or later and ELP to install. Issues and contributions now happen in the erlang-language-platform repository.

## What it is not
This repository is no longer active: it is archived.

## Alternatives
- erlang-language-platform: where development continues.
- Dialyzer: the historical tool, compared in the FAQ.

## For you
Skip: an archived, Erlang-specific repository; go through ELP if the need exists.
