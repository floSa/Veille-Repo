# sunface/rust-by-practice

> **Rust exercise book** in English and Chinese, to fix until it compiles.

## The problem
Reading a Rust tutorial is not enough to write a real project.

## What it actually does
Chapters by theme (ownership, traits, threads, async) with examples, exercises and practice.
Exercises can be edited and run online, with solutions.
Difficulty rated from one to four stars.

## How it is wired
```mermaid
flowchart TD
  SUM["en/src/SUMMARY.md"] --> EN["en/src"]
  EN --> BK["en/book.toml"]
  ZH["zh-CN/src"] --> BK
  EN --> SOL["solutions"]
  EN --> PR["practices"]
  BK --> DEP["en/deploy.sh"]
```

## Trying it
```bash
git clone https://github.com/sunface/rust-by-practice
cargo install mdbook
cd rust-by-practice && mdbook serve en/
```

## Cost and gotchas
Free, CC-BY-4.0. Read online at practice.rs; Cargo only for local execution.

## What it is not
Not a complete theoretical course.
Does not cover Rust applied to data.

## Alternatives
Rust By Example: source of part of the examples, more demonstration-oriented.

## For you
Watch: useful if you want to write Rust extensions for Python, otherwise no priority.
