# wvlet/wvlet

> Flow-style query language with a built-in columnar engine, which also compiles to SQL.

## The problem
SQL's syntactic order does not follow the actual flow of data, which makes complex queries painful to write and debug.

## What it actually does
`.wv` queries start with `from table` and then chain `where`, `group by`, `select`, `order by`, `limit`. The compiler checks types, then either the Wvlet engine runs them (JVM, native binary, Node.js, browser), or a generator produces SQL for DuckDB, Trino, Snowflake or Hive. It offers a REPL with completion, modular queries and a skill for coding agents.

## How it is wired
```mermaid
flowchart LR
    A["Requête .wv ou .sql"] --> B["Compilateur : analyse et types"]
    G["Bibliothèque standard"] -.-> B
    B --> C["Moteur Wvlet : JVM, Node, navigateur, natif"]
    B --> D["Générateur SQL"]
    D --> E["DuckDB, Trino, Snowflake, Hive"]
```

## Trying it
```text
/plugin marketplace add wvlet/wvlet
/plugin install wvlet@wvlet
```
No other install command in this README: see the documentation.

## Cost and gotchas
Free. The README claims speed comparable to DuckDB at scale 10 on TPC-H and TPC-DS, but points to the measurement page. The native engine runs on the JVM or as a binary; the exact install route is not detailed here.

## What it is not
Not a replacement for SQL everywhere: your tools and your team speak SQL. It is a syntax layer, not a database.

## Alternatives
Google SQL's pipe syntax, cited as adopting the same flow style.

## For you
Worth watching: interesting for writing and testing data pipelines in natural order and targeting several engines, but you need a team ready to adopt a new language.
