# iancanderson/ingreedy

> **Parses a recipe line into quantity, unit and ingredient, in Ruby.**

## The problem
Ingredient lists are free text.
They can be neither added up nor converted as they are.

## What it actually does
`Ingreedy.parse` extracts amount, unit and ingredient.
Amounts become rationals, or optionally stay as typed.
Dictionaries can be added for other languages.

## How it is wired
```mermaid
flowchart TD
  IN["lib/ingreedy.rb"] --> ROOT["root_parser.rb"]
  ROOT --> ING["ingreedy_parser.rb"]
  ING --> AM["amount_parser.rb"]
  AM --> RAT["rationalizer.rb"]
  DIC["dictionary.rb"] --> EN["en.yml"]
  ING --> MAP["unit_variation_mapper.rb"]
  MAP --> DIC
```

## Trying it
```bash
rspec spec
```

## Cost and gotchas
Free, but you need Ruby. No push since 2022.

## What it is not
It is not a language model: it is a dictionary-based parser.
A language that is not provided has to be described by hand.

## Alternatives
None cited in the README.

## For you
Skip: Ruby and unmaintained, even if the approach could inspire a parser in Python.
