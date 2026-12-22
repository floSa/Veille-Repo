# anoma/anoma

> **Elixir implementation** of the Anoma protocol, a node described by public specifications.

## The problem
A protocol described on paper is only usable with a node that runs it.

## What it actually does
The repository provides an Anoma node: a supervisor starts `lib/node.ex` and its modules.
Examples and tests accompany the code.
It can be run from a precompiled release, from source or in a Docker container.
User and developer documentation is announced but not yet available.

## How it is wired
```mermaid
flowchart TD
  M["mix.exs"] --> S["lib/supervisor.ex"]
  C["config/runtime.exs"] --> S
  S --> N["lib/node.ex"]
  N --> D["lib/node"]
  E["lib/examples"] --> D
  T["test"] --> D
```

## Trying it
```bash
mix deps.get
mix compile
iex -S mix
mix run --no-halt
```

## Cost and gotchas
Elixir, Rust, Protobuf and the `protoc-gen-elixir` plugin version 0.11.0 are required to compile.
Known issues affect the `enacl` and `cairo` dependencies.

## What it is not
Not a product documented for end users.
The README does not describe the protocol's uses and points to the specifications.

## Alternatives
None named in the README.

## For you
A decentralised protocol project unrelated to data or AI work: skip unless you have a specific interest in Elixir or Anoma.
