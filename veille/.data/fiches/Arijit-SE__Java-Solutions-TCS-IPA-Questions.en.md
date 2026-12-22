# Arijit-SE/Java-Solutions-TCS-IPA-Questions

> Collection of Java solutions to the questions of the TCS internal IPA exam.

## The problem
Employees preparing for this exam look for sample answers.

## What it actually does
Pairs, folder by folder, a text statement with its Java solution.
A few classic algorithms (palindrome, Fibonacci, prime numbers) are at the root.

## How it is wired
Simplified diagram based on the file tree.
```mermaid
flowchart TD
  TXT["IPA10/IPA10.txt"] --> SOL["IPA10/IPA10.java"]
  RM["README.md"] --> SOL
  RM --> PAL["Palindrome.java"]
  RM --> FIB["Fibonacci.java"]
  RM --> PRI["CountPrime.java"]
```

## Trying it
No command documented.

## Cost and gotchas
A JDK is needed to run the solutions. No license: reuse is not permitted by default.

## What it is not
It is neither a course nor a library, and nothing indicates that the solutions are tested.

## Alternatives
No alternative named in the README.

## For you
Skip it: preparation for a company-specific exam, of no interest for data or AI.
