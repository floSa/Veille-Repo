# rouge-ruby/rouge

> Syntax highlighter written in Ruby, now developed on Codeberg.

## The problem
Displaying colored source code on a site or in a terminal requires a parser per language.

## What it actually does
A language lexer splits the code into tokens, which a formatter styles.
Used as a library or through the `rougify` command.

## How it is wired
```mermaid
flowchart TD
  CLI["bin/rougify"] --> MCLI["rouge/cli.rb"]
  MCLI --> API["lib/rouge.rb"]
  API --> LEX["analyseurs de langages"]
  LEX --> FMT["formatter.rb"]
  SPEC["spec/lexers"] --> LEX
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; the real need is a Ruby environment.
The GitHub repository is no longer the place for issues or PRs.

## What it is not
Not the reference repository: the project has moved to Codeberg.
The README describes neither functions nor installation.

## Alternatives
No alternative named in the README.

## For you
Skip it here: follow Codeberg if your documentation depends on it.
