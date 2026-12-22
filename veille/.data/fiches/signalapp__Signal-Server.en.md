# signalapp/Signal-Server

> **Server of the Signal encrypted messenger**, published for anyone who wants to read or audit its code.

## The problem
Without public server code, there is no way to verify what an encrypted messenger's infrastructure does with messages.

## What it actually does
Multi-module Maven project: the logic is in `service/src`, clients arrive through `websocket-resources`.
FoundationDB is used for storage, `integration-tests` checks the whole.
The protocol is documented separately, on the Signal website.

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml + mvnw"] --> SS["service/src"]
  WS["websocket-resources/src"] --> SS
  AD["api-doc/src et grpc"] --> SS
  CFG["service/config sample.yml"] --> SS
  IT["integration-tests/src"] --> SS
  SS --> FDB["FoundationDB"]
```

## Trying it
```bash
./mvnw clean test
```

## Cost and gotchas
Java and the FoundationDB client library are required.
No direct technical support, only an unofficial community forum. Cryptographic software subject to export rules.

## What it is not
It is not a messaging server ready to host: the README describes neither deployment nor operations.
AGPL-3.0 requires publishing modifications to an exposed service.

## Alternatives
No alternative named in the README.

## For you
Skip: interesting to read for the architecture of a messenger, but of no use for data or MLOps work.
