# jcomellas/getopt

> **Erlang module** for command-line parsing with GNU getopt syntax.

## The problem
Parsing an escript's short and long options by hand is repetitive and error-prone.

## What it actually does
Offers `parse`, `tokenize` and `usage` from a list of option specifications.
Converts arguments to types (integer, boolean, binary), with default values.
Handles positional options, `--`, quotes and environment variables.
It all fits in `src/getopt.erl`.

## How it is wired
```mermaid
flowchart TD
  A["examples/ex1.erl"] --> B["src/getopt.erl"]
  C["test/getopt_test.erl"] --> B
  D["rebar.config"] --> B
  E["Makefile"] --> D
  F["src/getopt.app.src"] --> D
```

## Trying it
```bash
rebar3 compile
rebar3 eunit
```

## Cost and gotchas
Free. Erlang/OTP and rebar3 required.
A negative number must be written `--increment=-100`; no wildcard expansion.

## What it is not
It is not a CLI framework with documented subcommands.
According to the README, the tested Erlang versions stop at 20.

## Alternatives
None named in the README.

## For you
Skip outside an Erlang project, because Python already covers this need in your line of work.
