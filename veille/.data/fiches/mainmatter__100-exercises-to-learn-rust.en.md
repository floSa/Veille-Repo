# mainmatter/100-exercises-to-learn-rust

> A **progressive Rust course** in 100 exercises, for complete beginners in the language.

## The problem
Reading a Rust manual without practising does not make ownership or borrowing stick.

## What it actually does
An mdBook book points to numbered exercises, organised as a Cargo workspace.
Covers the basics through traits, threads and futures.
The wr runner validates the exercises one by one.
The solutions are in the solutions branch.

## How it is wired
```mermaid
flowchart TD
  SUM["book/src/SUMMARY.md"] --> CH["Chapitres 01 à 08"]
  CH --> EX["exercises/"]
  CAR["Cargo.toml workspace"] --> EX
  EX --> HP["helpers/common"]
  WR[".wr.toml"] --> EX
```

## Trying it
```bash
rustup update
```
The rest of the instructions are on rust-exercises.com.

## Cost and gotchas
Real requirement: up-to-date stable Rust; an IDE with rust-analyzer is recommended.
No licence declared: reuse of the content is not authorised by default.

## What it is not
Not a library nor an advanced course; the README does not address data use cases.

## Alternatives
None named in the README.

## For you
Watch: a good entry point if you want to write Rust extensions for Python tools, otherwise not a priority.
