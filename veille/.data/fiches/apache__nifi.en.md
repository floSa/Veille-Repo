# apache/nifi

> **Data flow platform** with visual design, delivery guarantees and traceability.

## The problem
Connecting many sources and destinations with scripts leaves no error recovery and no record of what passed through.

## What it actually does
Web interface to draw, drive and monitor versioned pipelines. Prioritisation, retries with backoff, clustering, lineage as a graph. Extensible processors, including in native Python, REST API, OIDC or SAML authentication.

## How it is wired
```mermaid
flowchart TD
  UI["Interface web"] --> RUN["Moteur de pipelines"]
  API["API REST"] --> RUN
  RUN --> EXT["Systèmes de données"]
  RUN --> PROV["Provenance"]
  C2["MiNiFi C2"] --> RUN
```

## Trying it
```bash
./mvnw install -T1C -am -pl :nifi-assembly
./bin/nifi.sh start
grep Generated logs/nifi-app*log
```

## Cost and gotchas
Free. Java 21 required, Python 3.10 optional. Credentials generated on first launch and a self-signed certificate at `https://localhost:8443/nifi`, to be replaced in production.

## What it is not
It is not a batch task orchestrator nor a training engine. RAM is not quantified in the README.

## Alternatives
None named in the README.

## For you
Solid for continuous ingestion with lineage in an enterprise; if your flows are scheduled Python batches, a lighter orchestrator is enough.
