# bellard/quickjs

> **Small embeddable JavaScript engine** written in C, with interpreter and compiler.

## The problem
Embedding a browser JavaScript engine in a program is heavy.

## What it actually does
The core is `quickjs.c`; `qjs` interprets and `qjsc` compiles.
Internal libraries for regular expressions and Unicode.
Tests and fuzzing come with it.

## How it is wired
```mermaid
flowchart TD
  qjs["qjs.c"] --> core["quickjs.c"]
  qjsc["qjsc.c"] --> core
  qjs --> libc["quickjs-libc.c"]
  core --> re["libregexp.c"]
  core --> uni["libunicode.c"]
```

## Trying it
No command documented in the README, which points to `doc/quickjs.html`.

## Cost and gotchas
Free; license to be confirmed in the sources. C compilation required.

## What it is not
Not a runtime like Node, with no built-in package ecosystem.
Not a guaranteed security sandbox: nothing says so.

## Alternatives
None cited in the README.

## For you
Keep in mind if an agent needs to run small JavaScript scripts in a lightweight process, provided you add the isolation yourself.
