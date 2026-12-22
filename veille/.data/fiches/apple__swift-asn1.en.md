# apple/swift-asn1

> **ASN.1 types and DER serialization in Swift, for developers working with cryptography.**

## The problem
Certificates and keys rely on ASN.1 and DER, which are tedious to parse correctly by hand.

## What it actually does
Represents an ASN.1 object as a tree of `ASN1Node`, parses it from DER bytes and reserializes it.
Provides basic types (integers, object identifiers, dates) and PEM handling.

## How it is wired
```mermaid
flowchart TD
  B["DER.swift"] --> A["ASN1.swift"]
  C["BER.swift"] --> A
  A --> D["Errors.swift"]
  E["ASN1Integer.swift"] --> B
  G["ObjectIdentifier.swift"] --> B
  H["PEMDocument.swift"] --> B
```

## Trying it
No shell command documented. Add `.package(url: "https://github.com/apple/swift-asn1.git", .upToNextMajor(from: "1.0.0"))` then the `SwiftASN1` product.

## Cost and gotchas
Free (Apache-2.0). Requires a Swift project.
Detailed documentation is outside the README.

## What it is not
Not an encryption or certificate validation library.
The README mainly presents DER, not the other ASN.1 encodings.

## Alternatives
None named in the README.

## For you
Skip: a Swift cryptography building block, useless as long as your pipelines are not written in Swift.
