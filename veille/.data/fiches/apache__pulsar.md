---
schema: 1
depot: apache/pulsar
source_readme_sha: 1dcfc6f78e855858
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/pulsar

> **Plateforme de messagerie publication-abonnement** distribuée, pour équipes de flux de données.

## Le problème
Des flux nombreux exigent ordre, persistance et isolation entre équipes.

## Ce que ça fait vraiment
Des brokers gèrent sujets et files, avec stockage persistant et archivage froid.
Multi-locataires, authentification, quotas et réplication géographique.
Des fonctions et connecteurs traitent les flux.

## Comment c'est branché
```mermaid
flowchart TD
  CL["pulsar-client"] --> PX["pulsar-proxy"]
  PX --> BR["pulsar-broker"]
  CL --> BR
  BR --> ML["managed-ledger"]
  ML --> TS["tiered-storage"]
  BR --> MD["pulsar-metadata"]
  IO["pulsar-io"] --> FN["pulsar-functions"]
  FN --> BR
```

## Essayer
```bash
./gradlew assemble
bin/pulsar standalone
./gradlew docker
```

## Coût et pièges
Besoin réel : JDK 21 et plus pour compiler, brokers et BookKeeper à exploiter. La mémoire est conséquente par nature, sans chiffre dans le README.

## Ce que ce n'est pas
Pas une base analytique.
Pas léger pour quelques messages par jour.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : pertinent pour des pipelines temps réel multi-équipes, surdimensionné sinon.

