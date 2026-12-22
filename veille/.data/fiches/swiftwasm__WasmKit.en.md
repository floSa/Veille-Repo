# swiftwasm/WasmKit

> **WebAssembly runtime written in Swift, embeddable and usable from the command line.**

## The problem
Running WebAssembly from Swift or on constrained hardware requires a lightweight engine.
Engines in C or Rust add dependencies.

## What it actually does
Parses the binary and text (WAT) formats, validates and executes, with partial WASI support.
Core with no external dependency or Foundation, compatible with Embedded Swift.
The Component Model is in progress; WebAssembly GC is not implemented.

## How it is wired
```mermaid
flowchart TD
  WAT["Sources/WAT"] --> WK["Sources/WasmKit"]
  WASI["Sources/WASI"] --> WK
  WIT["Sources/WIT"] --> OVL["WITOverlayGenerator"]
  OVL --> WK
  UT["VMGen.swift"] --> WK
  TS["Tests"] --> WK
```

## Trying it
```sh
git clone https://github.com/swiftwasm/WasmKit.git
cd WasmKit
swift run wasmkit-cli run ./Examples/wasm/hello.wasm
```

## Cost and gotchas
Free; Swift toolchain required (included from Swift 6.2 on Linux and macOS).
WASI 0.1 is not complete.

## What it is not
Not a documented JIT compilation engine, nor a browser environment.

## Alternatives
None named in the README.

## For you
Skip: useful only if you write Swift, which is not the usual data stack.
