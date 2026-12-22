# Mbed-TLS/TF-PSA-Crypto

> **C implementation of the PSA Cryptography API**, for embedded software and platforms.

## The problem
Using accelerators or secure elements without rewriting the application requires a stable cryptographic interface.

## What it actually does
Provides the `libtfpsacrypto` library: applications call the PSA API, keys are designated by identifiers, and the core routes to drivers (built-in, everest, p256-m). Mechanisms are selected by macros in `crypto_config.h`.

## How it is wired
```mermaid
flowchart TD
  API["include/psa/crypto.h"] --> CORE["core/"]
  CFG["configs/"] --> CORE
  CORE --> DISP["dispatch/"]
  DISP --> BUILT["drivers/builtin"]
  DISP --> P256["drivers/p256-m"]
  CORE --> PLAT["platform/"]
  TEST["tests/suites"] --> API
```

## Trying it
```bash
git submodule update --init
cmake -B /path/to/build_dir /path/to/TF-PSA-Crypto/source
cmake --build /path/to/build_dir
```

## Cost and gotchas
C99 compiler, CMake 3.20.2+ and Python 3.8+ for the development branch. The driver interface is not yet stable. Dual licence Apache-2.0 or GPL-2.0+ according to the README.

## What it is not
It is not a TLS stack. The PAKE extension remains partially non-compliant.

## Alternatives
No alternative named in the README.

## For you
Skip: embedded cryptography in C; in Python or MLOps you go through already integrated libraries.
