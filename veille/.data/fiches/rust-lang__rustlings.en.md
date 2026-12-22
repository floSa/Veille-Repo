# rust-lang/rustlings

> **Small terminal exercises to learn to read and write Rust.**

## The problem
Reading a book on Rust without practicing leaves compiler messages not understood.

## What it actually does
The learner picks an exercise, edits the file, runs it and moves on when it succeeds.
A watch mode reruns exercises and displays feedback.
Development commands check the exercise sets.

## How it is wired
```mermaid
flowchart TD
  CLI["main.rs"] --> INIT["init.rs"]
  CLI --> WATCH["watch.rs"]
  WATCH --> RUN["exercise.rs"]
  RUN --> CARGO["Cargo"]
  CLI --> STATE["app_state.rs"]
  CLI --> DEV["dev.rs"]
```

## Trying it
No command documented in the README: it points to rustlings.rust-lang.org.

## Cost and gotchas
Free. The Rust toolchain (Cargo) is required.

## What it is not
It is not a complete course: the README recommends following it alongside the official Rust book.
This sheet rests on a very short README.

## Alternatives
None named in the README.

## For you
Worth watching: a good entry point if you want to write Rust extensions to speed up Python, useless otherwise.
