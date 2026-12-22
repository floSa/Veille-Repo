# apple/swift-certificates

> **Swift library to create, read and verify X.509 certificates.**

## The problem
Verifying a peer's identity or talking to a certificate authority requires handling a complex format.

## What it actually does
Serializes, deserializes and creates X.509 certificates, with a default verifier and built-in policies. Builds with SwiftPM or CMake; threshold benchmarks track performance.

## How it is wired
```mermaid
flowchart TD
  PKG["Package.swift"] --> X["Sources/X509"]
  CM["CMakeLists.txt"] --> X
  X --> INT["_CertificateInternals"]
  TEST["Tests/X509Tests"] --> X
  BENCH["Benchmarks"] --> X
  THR["Thresholds"] --> BENCH
```

## Trying it
```bash
cd Benchmarks
swift package benchmark
```

## Cost and gotchas
Free, for a Swift project. The benchmarks require the jemalloc library.

## What it is not
It is not a certificate authority or a TLS implementation.

## Alternatives
None named in the README.

## For you
Skip, as it is a security building block for Swift, useless in a Python workflow.
