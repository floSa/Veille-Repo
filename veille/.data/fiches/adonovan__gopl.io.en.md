# adonovan/gopl.io

> **Example programs from the book The Go Programming Language, organised by chapter.**

## The problem
Reading a programming book without being able to run its examples limits learning.

## What it actually does
One folder per chapter, from `ch1` to `ch13`, and one subfolder per program: basics, methods and interfaces, concurrency, testing and low level.

## How it is wired
```mermaid
flowchart TD
  c1["ch1/helloworld"] --> c5["ch5/findlinks3"]
  c5 --> c7["ch7/eval"]
  c7 --> c8["ch8/crawl3"]
  c8 --> c9["ch9/memo5"]
  c9 --> c11["ch11/word2"]
  c7 --> c12["ch12/sexpr"]
```

## Trying it
```bash
export GOPATH=$HOME/gobook
go get gopl.io/ch1/helloworld
$GOPATH/bin/helloworld
```

## Cost and gotchas
The README announces CC BY-NC-SA 4.0 (no commercial use) whereas GitHub detects no licence. The `go get` commands with GOPATH date from an earlier era of Go.

## What it is not
Not the book itself, nor code to reuse in production.

## Alternatives
No alternative named in the README.

## For you
Skip unless you are learning Go with this book.
