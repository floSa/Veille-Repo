---
schema: 1
depot: uber/uForwarder
source_readme_sha: ca756f6e592923b9
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# uber/uForwarder

> **Proxy Kafka vers consommateurs** par gRPC, pour équipes gérant des files asynchrones à grande échelle.

## Le problème
Avec Kafka, le parallélisme est limité par les partitions et un message bloquant retarde la file.

## Ce que ça fait vraiment
Lit Kafka et pousse les messages aux consommateurs par gRPC, hors ordre, au moins une fois.
Ajoute file de retry, file morte, contrôle de débit et détection de blocage en tête.
Un contrôleur et des workers sont lancés depuis la même image.

## Comment c'est branché
```mermaid
flowchart TD
  A["uforwarder/src"] --> B["uforwarder-core/src"]
  B --> C["idl/src protos"]
  D["uforwarder-client/src"] --> C
  E["sample-consumer/src"] --> D
  B --> F["instrumentation/src"]
  G["uforwarder-image Dockerfile"] --> A
```

## Essayer
```bash
./gradlew jar
./gradlew test
cd uforwarder-image/build/docker
docker build -t uforwarder:latest .
./gradlew uforwarder-sample-consumer:bootRun
```

## Coût et pièges
Java 11+, Docker 24+, Kafka 2.8+ et ZooKeeper 3.4+. Aucune licence déclarée, à clarifier avant tout usage.

## Ce que ce n'est pas
Ce n'est pas un broker et il ne garantit ni l'ordre ni l'unicité de livraison.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour des files de tâches d'inférence lentes sur Kafka, mais la licence absente bloque l'adoption.

