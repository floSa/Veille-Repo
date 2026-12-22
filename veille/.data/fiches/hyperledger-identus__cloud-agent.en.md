# hyperledger-identus/cloud-agent

> **Server-side decentralized identity agent**, for issuing and verifying verifiable credentials.

## The problem
Self-sovereign identity protocols require complex cryptography and agent-to-agent exchanges.

## What it actually does
REST API to issue, hold and verify JWT-VC, SD-JWT-VC and AnonCreds credentials (the README's introduction says "coming soon" for the last one).
DIDComm V2, `did:prism` and `did:peer` methods, multi-tenancy, webhooks.
Cardano as the registry, Vault for secrets.
A business controller, in the language of your choice, drives the agent over HTTP.

## How it is wired
```mermaid
flowchart TD
E["Contrôleur métier"] --> CA["Cloud Agent"]
CA --> CASTOR["castor"]
CA --> POLLUX["pollux"]
CA --> CONNECT["connect"]
CA --> VAULT["Vault"]
CA --> PRISM["PRISM Node"]
CA --> EVENT["event-notification"]
```

## Trying it
```bash
sbt clean compile test docker:publishLocal
curl http://localhost:8080/cloud-agent/_system/health
```

## Cost and gotchas
Java 21 and sbt to compile; at least 2 GB of RAM in the development configuration.
Agent and PRISM Node versions must match, according to the README's table.

## What it is not
Not a mobile wallet.
The development configuration does not persist DIDs.

## Alternatives
None named in the README.

## For you
Skip as long as there is no need for verifiable identity, because the stack to operate is heavy.
