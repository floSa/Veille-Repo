# rustls/rustls

> **TLS library in Rust, client and server, with a swappable cryptographic provider.**

## The problem
Configuring TLS by hand exposes you to obsolete or unsafe options.

## What it actually does
Implements TLS 1.2 and 1.3 on client and server side, with no obsolete cryptography option by default.
Delegates primitives to a provider: `rustls-aws-lc-rs` (recommended, post-quantum) or `rustls-ring`.
Is validated by tests, bogo conformance, fuzzing and benchmarks.

## How it is wired
```mermaid
flowchart TD
  EX["examples/src"] --> UTIL["rustls-util"]
  UTIL --> LIB["rustls/src"]
  AWS["rustls-aws-lc-rs"] --> LIB
  TST["rustls-test/tests"] --> LIB
  BOGO["bogo/src"] --> LIB
  FUZZ["fuzz/fuzzers"] --> LIB
```

## Trying it
```bash
cargo run --bin tls-client-mio -- --http jbp.io
cargo run --bin tls-server-mio -- --certs test-ca/rsa-2048/end.fullchain --key test-ca/rsa-2048/end.key -p 8443 echo
```

## Cost and gotchas
Free; license not identified by GitHub, to be read in the repository.
Since version 0.24, you must explicitly supply the cryptographic provider; aws-lc-rs compiles poorly on some platforms.

## What it is not
Not a ready-to-use TLS server or proxy.
The API may still change.

## Alternatives
tofay/rustls-openssl: an OpenSSL-based provider if that is a constraint.
microsoft/rustls-symcrypt: for Microsoft's SymCrypt.

## For you
Worth watching: you will mostly use it indirectly, through Rust tools, and rarely by hand in data.
