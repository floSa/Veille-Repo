# pinterest/elixir-thrift

> **Implementation of Thrift in Elixir, with code generation, clients and servers.**

## The problem
Talking to Thrift services from Elixir goes through Apache's Erlang implementation.
It interprets the structures at each serialization.

## What it actually does
Parses the IDL and generates Elixir code specific to each struct and service.
Provides clients and servers for the binary protocol with framed transport.
A Mix task automates generation.

## How it is wired
```mermaid
flowchart TD
  MIX["compile.thrift.ex"] --> PAR["parser.ex"]
  LEX["thrift_lexer.xrl"] --> PAR
  PAR --> AST["ast.ex"]
  AST --> GEN["generator.ex"]
  GEN --> CLI["framed/client.ex"]
  GEN --> SRV["framed/server.ex"]
```

## Trying it
```bash
pip install thrift-tools
sudo thrift-tool --iface eth0 --port 9090 dump --show-all --pretty
```
The Mix dependency is added to `mix.exs`: `{:thrift, github: "pinterest/elixir-thrift"}`.

## Cost and gotchas
Free. Only the binary protocol and framed transport are supported, and version 2.0 was announced as in progress.

## What it is not
It is not a Thrift implementation where protocols and transports combine freely.
Last push in 2023.

## Alternatives
No repository named; the README compares itself to the Erlang implementation of Apache Thrift.

## For you
Skip unless you have a Thrift service in Elixir: niche and without recent activity.
