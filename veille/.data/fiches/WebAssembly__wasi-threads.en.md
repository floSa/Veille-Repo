# WebAssembly/wasi-threads

> **Legacy WASI proposal for creating threads in WebAssembly, intended for Preview 1 engines.**

## The problem
The WebAssembly threads proposal provides shared memory and atomics, but no way to start a thread outside the browser.

## What it actually does
Defines a single function, `wasi_thread_spawn`, which re-instantiates the module on the same shared memory.
A test suite in C and WAT checks thread creation and exit.
Wasmtime, WAMR, Wasmer and toywasm support it.

## How it is wired
```mermaid
flowchart TD
  A["README.md"] --> B["wasi-threads.wit.md"]
  B --> C["wasi-threads.abi.md"]
  I["test/build.sh"] --> J["build-c.sh"]
  I --> K["build-wat.sh"]
  K --> G["wasi_threads_spawn.wat"]
  G --> D["manifest.json"]
```

## Trying it
No command documented.

## Cost and gotchas
Free, but no licence declared in the catalogue.
One instance per thread uses more memory and hampers `dlopen()`.

## What it is not
Not the future of WASI threads: work continues in shared-everything-threads.
Not full POSIX compatibility (`pthread_cancel` ruled out).

## Alternatives
- WebAssembly/shared-everything-threads: the path targeted for WASI 0.2 and beyond.
- WebAssembly/wasi-parallel: OpenMP-style parallel loop.

## For you
Skip: a proposal on its way out, of no use to a data profile outside Preview 1 engines.
