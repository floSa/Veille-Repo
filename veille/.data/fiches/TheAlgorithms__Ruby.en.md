# TheAlgorithms/Ruby

> **Classic algorithms in Ruby** written for learning purposes.

## The problem
Learning an algorithm requires a readable example in the language being studied.

## What it actually does
Standalone files by theme: data structures, sorts, searches, mathematics, ciphers.

## How it is wired
Simplified diagram based on this note, with the diagram's names.
```mermaid
flowchart TD
  D["DIRECTORY.md"] --> S["sorting/quicksort.rb"]
  D --> DS["data_structures/"]
  D --> M["maths/prime_number.rb"]
  R["Rakefile"] --> S
  C["ciphers/rsa.rb"] --> M
```

## Trying it
No documented command.

## Cost and gotchas
Free. You need Ruby to run the files.

## What it is not
It is not a production library: the standard library is often more efficient.

## Alternatives
None cited in the README.

## For you
Skip it, since Ruby is not a language in your field.
