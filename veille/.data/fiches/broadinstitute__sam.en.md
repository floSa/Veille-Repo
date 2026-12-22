# broadinstitute/sam

> **Policy-based IAM service** in Scala, for platforms such as Terra.

## The problem
Each application reimplements who can do what on which resource.

## What it actually does
A policy associates subjects (users, groups) with actions and roles on a resource.
Hierarchical resources, public policies, types defined in configuration.
Synchronizes Google groups and service accounts. Authentication is done upstream.

## How it is wired
```mermaid
flowchart TD
  CONF["reference.conf"] --> MAIN["src/main"]
  SBT["build.sbt"] --> MAIN
  MAIN --> DOCK["docker/"]
  DOCK --> AUTO["automation/"]
  MAIN --> PACT["pact4s/"]
  MAIN --> GEN["codegen_java/"]
```

## Trying it
```bash
./docker/build.sh jar -d build
sh docker/run-postgres.sh start
sh docker/run-proxy.sh start
sbt run
```

## Cost and gotchas
JDK 17, sbt and PostgreSQL; local launch requires the Broad's VPN and internal secrets.
Google integration requires a GSuite domain.

## What it is not
Not an identity provider: OAuth and the OIDC proxy are external.
Not designed for easy launch outside the Broad.

## Alternatives
Not documented.

## For you
Watch as a reference for an authorization model on research data, without adopting it: too tied to the Broad's infrastructure.
