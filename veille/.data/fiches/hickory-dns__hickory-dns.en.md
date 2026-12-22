# hickory-dns/hickory-dns

> **DNS server, client and resolver** in Rust, for network operators and developers.

## The problem
DNS servers written in memory-unsafe languages are exposed to critical vulnerabilities.

## What it actually does
Provides the `hickory-dns` binary and protocol, server and resolution crates, with DNSSEC, DNS-over-TLS, DNS-over-HTTPS and dynamic updates. Formerly Trust-DNS.

## How it is wired
```mermaid
flowchart TD
  bin["hickory-dns.rs"] --> srv["crates/server"]
  util["util/"] --> res["crates/resolver"]
  res --> net["crates/net"]
  srv --> net
  net --> proto["crates/proto"]
  fuzz["fuzz_targets"] --> proto
```

## Trying it
```bash
cargo build --release -p hickory-dns
cargo install --bin resolve hickory-util
resolve www.example.com.
```

## Cost and gotchas
Free; Rust and a cryptographic provider (aws-lc-rs or ring) to choose. Offline zone signing is not supported.

## What it is not
Not complete yet: incremental zone transfer and NOTIFY are missing. DDoS protection is only announced "to a certain extent".

## Alternatives
None named in the README.

## For you
Ignore: network infrastructure, to consider only if you write Rust and need an embedded resolver.
