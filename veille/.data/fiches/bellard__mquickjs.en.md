# bellard/mquickjs

> **Tiny JavaScript engine** for embedded systems, with a strict subset of ES5.

## The problem
Ordinary JavaScript engines require too much memory for a microcontroller.

## What it actually does
Compiles and runs JavaScript with 10 kB of RAM and about 100 kB of ROM. Allocates only within a supplied buffer, with a compacting garbage collector. Produces bytecode executable from ROM. `mqjs` REPL with a memory limit.

## How it is wired
```mermaid
flowchart TD
  MJ["mqjs.c REPL"] --> MQ["mquickjs.c"]
  BD["mquickjs_build.c"] --> ST["mqjs_stdlib.c"]
  ST --> MJ
  MQ --> CU["cutils.c et dtoa.c"]
  MQ --> LM["libm.c"]
  TM["tests/mandelbrot.js"] --> MJ
```

## Trying it
```bash
make test
./mqjs --memory-limit 10k tests/mandelbrot.js
./mqjs -o mandelbrot.bin tests/mandelbrot.js
./mqjs -b mandelbrot.bin
```

## Cost and gotchas
Free. Bytecode is not verified: only run trusted code. On the C side, objects move, so protected references are needed.

## What it is not
It is not full QuickJS: no Node modules, no arrays with holes, only `Date.now` for dates.

## Alternatives
- bellard/quickjs: the full engine it derives from, for the rest of the language.

## For you
An interesting curiosity for isolating small scripts with bounded memory, far from your everyday data work.
