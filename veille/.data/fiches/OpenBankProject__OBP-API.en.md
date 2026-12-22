# OpenBankProject/OBP-API

> **Open banking API** in Scala that standardises access to accounts and transactions across several banks.

## The problem
Each core banking system has its own quirks, which holds back third-party applications.

## What it actually does
An http4s API with several versions in parallel, OAuth 2, OIDC or Direct Login authentication, shareable views with redaction and annotations, rate limits, webhooks and email sending.
Tested databases: PostgreSQL, MS SQL and H2.

## How it is wired
```mermaid
flowchart TD
  A["pom.xml"] --> F["obp-api/pom.xml"]
  A --> E["obp-commons"]
  F --> D["obp-api/src"]
  D --> E
  H["mtls-nginx"] --> D
  G["docker"] --> D
```

## Trying it
```bash
docker pull openbankproject/obp-api
export MAVEN_OPTS="-Xmx3000m -Xss2m"
mvn -DwildcardSuites=code.api.directloginTest test
```

## Cost and gotchas
Compiling needs JDK 25, Maven and up to 6 GB of memory. AGPL: any modification exposed over the network must be published.
`hostname` is mandatory, and emails are ignored without `portal_external_url`.

## What it is not
It is not a ready-made connector to your bank: you need an adapter or the sandbox data.
The web portal has been removed from the repository.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip unless you have a fintech or open banking project, as the JVM setup is heavy; the sandbox could supply test transactions.
