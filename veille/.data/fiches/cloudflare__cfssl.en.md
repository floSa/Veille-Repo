# cloudflare/cfssl

> **PKI toolkit** for creating, signing and bundling TLS certificates.

## The problem
Running an internal certificate authority by hand with openssl is error-prone.

## What it actually does
Generates keys and CSRs, signs certificates and builds chains.
Used from the command line or as an HTTP server (port 8888 by default).
multirootca manages several keys; cfssljson writes the files; OCSP for revocation.

## How it is wired
```mermaid
flowchart TD
  CF["cmd/cfssl"] --> CLI["cli/cli.go"]
  CLI --> SRV["cli/serve"]
  SRV --> API["api"]
  API --> SIG["signer/local"]
  SIG --> CFG["config/config.go"]
  SIG --> DB["certdb"]
```

## Trying it
```bash
go install github.com/cloudflare/cfssl/cmd/...@latest
cfssl genkey -initca csr.json | cfssljson -bare ca
```

## Cost and gotchas
Actual requirement: Go 1.20 or later to compile, or prebuilt binaries.
Protecting the authority's key remains your job.

## What it is not
Not a public certificate service. The Go shipped in RHEL repositories is not suitable.

## Alternatives
None named in the README.

## For you
Watch: useful the day you need to put mutual TLS on the internal services of an ML platform.
