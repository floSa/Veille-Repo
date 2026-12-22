# TheOdinProject/ruby-exercises

> **Ruby exercises with prewritten tests, companions to The Odin Project curriculum.**

## The problem
A beginner needs to check their solutions while following the lessons.

## What it actually does
Offers exercises by theme, with RSpec tests that guide towards the solution. A script generates the structure of a new exercise; the solutions are provided separately and pass the same tests.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/generate_exercise"] --> GEN["exercise_generator.rb"]
  GEN --> TPL["spec_helper.rb"]
  GEN --> EXO["exercises/"]
  SPEC["spec/"] --> EXO
  GEN --> SOL["solutions/"]
```

## Trying it
```bash
gem install rspec
rspec
rbenv rehash
```

## Cost and gotchas
Ruby and RSpec to install. Do each folder only when the lesson asks for it; do not send your solutions as pull requests.

## What it is not
It is not a standalone course nor a Ruby library.

## Alternatives
None named in the README.

## For you
Skip, as this is Ruby learning material, outside the data and AI stack.
