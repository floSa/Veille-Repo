# quickjs-ng/quickjs

> Small embeddable JavaScript engine, a community continuation of QuickJS, for developers of native applications.

## The problem
Embedding JavaScript in a program without dragging in a heavy engine, when the original QuickJS had gone dormant.

## What it actually does
Runs JavaScript, targeting the most recent ECMAScript specification.
The `quickjs.c` core relies on its own modules for regular expressions, Unicode and numbers.
`qjs` is the interpreter, `qjsc` the compiler, `run-test262` checks conformance.

## How it is wired
```mermaid
flowchart TD
  QJSM["qjs.c"] --> LIBC["quickjs-libc.c"]
  QJSC["qjsc.c"] --> LIBC
  LIBC --> QJS["quickjs.c"]
  QJS --> LRE["libregexp.c"]
  LRE --> LUNI["libunicode.c"]
  QJS --> DTOA["dtoa.c"]
  T262["run-test262.c"] --> QJS
```

## Trying it
No command documented in the README, which points to the project website.

## Cost and gotchas
Free, MIT. C integration to compile; the details are outside the README.

## What it is not
Neither a full server runtime nor Fabrice Bellard's original project: it is a fork.
Compatibility with the Node ecosystem is not documented.

## Alternatives
- Original QuickJS (bellard.org): if you want the original authors' version.

## For you
Keep an eye on it: useful for running generated JavaScript in an embedded sandbox, marginal in data.
