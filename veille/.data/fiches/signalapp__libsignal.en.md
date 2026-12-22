# signalapp/libsignal

> **Cryptographic libraries** of Signal's clients and servers, written in Rust, exposed in Java, Swift, TypeScript.

## The problem
Reimplementing the Signal protocol and its primitives on every platform multiplies the risk of cryptographic errors.
Signal needs a common foundation for its applications and its servers.

## What it actually does
Implements the Signal protocol with Double Ratchet, primitives such as AES-GCM, attestation of SGX enclaves and HSMs.
Provides the zero-knowledge proofs for groups, usernames and PIN-derived keys.
"Bridge" layers (JNI, Node, C) wrap the Rust crates for each language.

## How it is wired
```mermaid
flowchart TD
  P["protocol crate"] --> J["JNI bridge crate"]
  P --> N["Node-API bridge crate"]
  P --> F["C-API bridge crate"]
  J --> A["java/client"]
  N --> NP["node package"]
  F --> S["LibSignalClient"]
```

## Trying it
```bash
apt-get install clang libclang-dev cmake make protobuf-compiler libprotobuf-dev python3 git
cargo build
cargo test
```

## Cost and gotchas
Free, but AGPL-3.0: any integration into a service requires publishing the code. Building requires Rust, Clang, CMake, protoc and Python 3.9+, plus JDK 21 and the NDK for Android.

## What it is not
Use outside Signal is not supported and the APIs may change without notice.
Published packages are published for Signal's own needs.

## Alternatives
Not documented in the README.

## For you
Skip as a dependency: AGPL and no support outside Signal; read it only to study a multi-language Rust architecture.
