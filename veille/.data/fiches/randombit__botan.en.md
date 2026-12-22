# randombit/botan

> **C++ cryptography library with TLS, PKI and post-quantum algorithms.**

## The problem
Assembling TLS, certificates and modern ciphers in C++ without a solid library is risky.

## What it actually does
It covers TLS 1.2 and 1.3, X.509, AEAD ciphers, password hashing, PKCS#11 and TPM.
It includes ML-KEM, ML-DSA and SLH-DSA.
C++, C and Python APIs are provided, with a command-line tool.
The build is modular.

## How it is wired
```mermaid
flowchart TD
  CF["configure.py"] --> BD["src/build-data"]
  BD --> LIB["src/lib"]
  LIB --> CLI["src/cli"]
  TST["src/tests"] --> LIB
  SCR["src/scripts"] --> TST
  SCR --> API["doc/api_ref"]
```

## Trying it
No command documented. Botan is also packaged in Fedora, Debian, Arch and Homebrew.

## Cost and gotchas
Free under simplified BSD; build it or install it through your distribution.
Botan2 has been end-of-life since 2025: go with Botan3.

## What it is not
Not a turnkey protocol or a security guarantee: misusing the primitives remains possible.

## Alternatives
No alternative named in the README.

## For you
Worth knowing if you need to encrypt data from C++, but common data needs rarely go that way.
