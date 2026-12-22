# EndlessCheng/codeforces-go

> **Algorithm templates in Go and contest solutions, commented in Chinese.**

## The problem
In competitive programming, rewriting trees, graphs or combinatorics from memory costs time and bugs.
References are scattered.

## What it actually does
Organises templates in Go: data structures, graphs, mathematics, dynamic programming, strings.
Provides ranked exercise lists, LeetCode and Codeforces solutions.
Describes a testing mode with comparison against an exhaustive solution.

## How it is wired
```mermaid
flowchart TD
  README["README.md"] --> CP["copypasta"]
  CP --> TPL["template/generator.go"]
  TPL --> MAIN["main"]
  TPL --> LC["leetcode"]
  CP --> ATC["misc/atcoder"]
  CP --> LUO["misc/luogu"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Documentation in Chinese.
Contest code: review it before any production use.

## What it is not
Not a Go library to import into a service.
Not a beginners' course.

## Alternatives
None cited as a competitor; OI Wiki and CP-Algorithms appear among the resources.

## For you
Skip it unless preparing algorithm interviews in Go: unrelated to everyday data work.
