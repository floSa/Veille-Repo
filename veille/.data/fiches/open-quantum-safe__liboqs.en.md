# open-quantum-safe/liboqs

> C library of post-quantum algorithms, for cryptographic research and prototyping.

## The problem
Current public-key algorithms would be threatened by quantum computers, and the replacements have yet to be proven.

## What it actually does
It gathers key encapsulation and signature mechanisms behind a common API.
It covers notably ML-KEM, ML-DSA, SLH-DSA, LMS and XMSS.
It provides tests and performance measurement programs.

## How it is wired
```mermaid
flowchart TD
  cm["CMakeLists.txt"] --> kem["src/kem/kem.c"]
  kem --> ml["src/kem/ml_kem"]
  cm --> sig["src/sig"]
  sig --> dsa["src/sig/ml_dsa"]
  cm --> stf["src/sig_stfl"]
```

## Trying it
```bash
git clone -b main https://github.com/open-quantum-safe/liboqs.git
cd liboqs
mkdir build && cd build
cmake -GNinja ..
ninja
ninja run_tests
```

## Cost and gotchas
Free; CMake, Ninja and GCC 7.1 at least. Not all algorithms have the same level of support.

## What it is not
Not meant for production or sensitive data, according to the README.
Not a ready-to-use TLS protocol.

## Alternatives
None named as a replacement in the README.

## For you
Watch if you have to anticipate the post-quantum migration of your data; no direct use in data or AI today.
