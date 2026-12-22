# suhdonghwi/nuri

> **Functional programming language written in Korean, implemented in Haskell.**

## The problem
Common languages rely on English and its syntax, which puts off Korean beginners.

## What it actually does
Functions are verbs or adjectives; Korean particles allow arguments to be reordered. Partial application, constants only. The code is compiled into Haneul instructions.

## How it is wired
```mermaid
flowchart TD
  MA["app/Main.hs"] --> PA["Nuri/Parse.hs"]
  PA --> EX["Parse/Expr.hs"]
  PA --> ST["Parse/Stmt.hs"]
  EX --> CE["Codegen/Expr.hs"]
  ST --> CS["Codegen/Stmt.hs"]
  CE --> HB["Haneul/Builder.hs"]
  CS --> HB
  HB --> SE["Haneul/Serial.hs"]
```

## Trying it
No command documented in the README, which refers to an online playground.

## Cost and gotchas
Free. Language not stabilized, no official release; 0.2.1 documentation in Korean.

## What it is not
Not a production language. No library ecosystem described.

## Alternatives
None cited in the README.

## For you
Skip: a linguistic curiosity, of interest only for studying compilers.
