# sasa1977/elixir-in-action

> Companion **code** for the book Elixir in Action, third edition, for its readers.

## The problem
Retyping a book's examples by hand is slow and error-prone.
The repository provides them ready to compile.

## What it actually does
One folder per chapter, from a simple to-do list to a complete application.
The progression goes from pure functions to processes, supervision, a web server and a Docker release.
A `.tool-versions` file pins the Elixir and Erlang versions.

## How it is wired
```mermaid
flowchart TD
  C4["ch04 todo_crud.ex"] --> C5["ch05 todo_server.ex"]
  C5 --> C6["ch06 server_process.ex"]
  C6 --> C7["ch07 lib/todo/cache.ex"]
  C7 --> C8["ch08 system.ex"]
  C8 --> C11["ch11 lib/todo/web.ex"]
  C11 --> C13["ch13 Dockerfile"]
```

## Trying it
```bash
asdf install
```

## Cost and gotchas
Free, but Elixir 1.15, Erlang 26.x and git are required. Without the book, the explanations are missing.

## What it is not
It is neither the book nor a library to integrate.
No license declared: reuse of the code is not permitted by default.

## Alternatives
Not documented (previous editions are only mentioned).

## For you
Skip unless you are reading the book: the code only has value with it, and Elixir remains outside the usual data stack.
