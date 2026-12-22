# kunal-kushwaha/DSA-Bootcamp-Java

> **Material for a course** on data structures and algorithms in Java, to prepare for interviews.

## The problem
Preparing technical interviews without an ordered progression leads to gaps.

## What it actually does
It gathers a syllabus (`SYLLABUS.md`), lecture folders with standalone Java code and exercise statements.
The progression goes from Java basics to trees, heaps, hash tables and Huffman coding.
The videos are on YouTube; exercise solutions are redirected to LeetCode.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> S["SYLLABUS.md"]
  S --> L["lectures/"]
  S --> A["assignments/"]
  L --> B["05 bases Java"]
  B --> Re["14 récursivité"]
  Re --> D["18 à 19 listes et piles"]
  D --> T["20 arbres"]
```

## Trying it
No documented command: open a lecture folder and run its Java file.

## Cost and gotchas
Free, but no declared license: reuse is not permitted by default.
JDK needed to run the code. Last push in 2024.

## What it is not
Not a reusable library: each folder is independent.
The repository does not contain the exercise solutions.

## Alternatives
not documented

## For you
Skip it: a Java course for interviews, with no license and nothing for a data or AI profile working in Python.
