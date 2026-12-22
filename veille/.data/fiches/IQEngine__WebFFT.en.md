# IQEngine/WebFFT

> **FFT meta-library** for the web, which picks the fastest JavaScript or WebAssembly implementation.

## The problem
The performance of an FFT varies with the browser and the machine, and no library wins everywhere.

## What it actually does
Groups several sub-libraries behind a single interface.
`profile()` times them and keeps the best one for subsequent calls.
Handles complex, real (`fftr`) and 2D FFTs; the size must be a power of two.

## How it is wired
```mermaid
flowchart TD
  idx["lib/index.js"] --> cap["checkCapabilities.js"]
  idx --> kiss["kissfft/webfftWrapper.js"]
  idx --> wasm["wasmfft/wasmfftWrapper.js"]
  idx --> srt["sortPerformance.js"]
  app["site/src/App.tsx"] --> ww["webworker.tsx"]
  ww --> idx
```

## Trying it
```bash
npm run test
```
In code: `import webfft from "webfft"`, then `new webfft(1024)` and `fft.profile()`.

## Cost and gotchas
Free, MIT. Call `dispose()` to free Wasm memory. Archived repository.

## What it is not
It is no longer maintained.
The README's speed slogan is not an independent benchmark.

## Alternatives
No alternative named in the README apart from the bundled sub-libraries.

## For you
Skip: archived; the idea of profiling several implementations at startup is the only point to keep.
