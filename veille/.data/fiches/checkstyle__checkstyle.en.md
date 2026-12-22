# checkstyle/checkstyle

> **Java style checker** that enforces a configurable coding standard.

## The problem
Without automatic checking, Java conventions drift and clutter reviews.

## What it actually does
Reads Java files and an XML configuration, then reports violations.
Rules apply to the syntax tree: coding, Javadoc, indentation.
Usable from the command line or in a Maven build, with an interface to explore the tree.

## How it is wired
```mermaid
flowchart TD
  CLI["Main.java"] --> CFG["Configuration"]
  CLI --> CH["Checker"]
  CH --> PAR["Analyse Java"]
  PAR --> AST["Arbre syntaxique"]
  AST --> CK["checks : coding, javadoc"]
  CK --> V["Violations"]
  V --> L["Audit listeners"]
```

## Trying it
```bash
java -jar checkstyle-10.18.1-all.jar -c config.xml Test.java
```

## Cost and gotchas
Real requirement: Java. The value depends on the time spent writing the configuration.

## What it is not
Not an automatic formatter: it reports, it does not fix.
Not a general bug or vulnerability detector.

## Alternatives
None named in the README.

## For you
Skip unless you maintain Java, for example around Spark or Flink.
