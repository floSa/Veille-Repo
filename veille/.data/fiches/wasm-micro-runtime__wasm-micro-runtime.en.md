# wasm-micro-runtime/wasm-micro-runtime

> Lightweight, configurable WebAssembly runtime, for embedded systems, edge and secure environments.

## The problem
Running WebAssembly on low-resource devices requires a runtime with a very small footprint.

## What it actually does
WAMR provides a core (VMcore) that runs Wasm modules in interpreter, AoT or JIT mode, the `iwasm` binary with WASI and the `wamrc` AoT compiler. It offers Go, Python and Rust bindings, SGX support, multithreading and sockets. The core is a few tens of KB according to the README.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Module Wasm"] --> B["wamrc (compilateur AoT)"]
  B --> C["Fichier AoT"]
  A --> D["VMcore"]
  C --> D
  D --> E["iwasm (WASI, CLI)"]
```

## Trying it
```bash
# Aucune commande dans le README : les guides « Build VM core » et
# « Build iwasm » sont des pages de documentation liées.
```

## Cost and gotchas
Free. Building goes through CMake and depends on the target platform. The repository moved to a different GitHub organization, and the wamr.dev domain has not yet been transferred.

## What it is not
Not a browser nor a server-oriented runtime: it targets embedded. Ports to other languages are separate repositories.

## Alternatives
No alternative named in the README.

## For you
Watch: useful only for embedded inference or plugins at the edge; otherwise outside your scope.
