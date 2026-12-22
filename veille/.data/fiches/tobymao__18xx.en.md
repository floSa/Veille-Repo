# tobymao/18xx

> **Free website for playing the 18xx railway board games online.**

## The problem
18xx games are long, complex to score and hard to gather around a table.

## What it actually does
Ruby application with PostgreSQL and Redis, behind Nginx. The `lib/engine` engine applies player actions and the rules of each title, published with the agreement of the rights holders.

## How it is wired
```mermaid
flowchart TD
  NG["nginx 18xx.conf"] --> API["api.rb"]
  API --> RT["routes"]
  RT --> EN["lib/engine"]
  RT --> MD["models"]
  RT --> AU["lib/auth.rb"]
  API --> RD["redis"]
  SP["spec/lib"] --> EN
```

## Trying it
No command documented in the README; see `DEVELOPMENT.md`.

## Cost and gotchas
Requires Ruby, PostgreSQL and Redis. Reusing a title elsewhere requires the consent of the designer or publisher.

## What it is not
Not a generic royalty-free engine for any game. The license is not identified.

## Alternatives
None cited in the README.

## For you
Skip for work; the engine with replayable actions can serve as a design example.
