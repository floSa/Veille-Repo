---
schema: 1
depot: confluentinc/librdkafka
source_readme_sha: 16bf435b52c5d052
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: adopter
---

# confluentinc/librdkafka

> Client Apache Kafka en C et C++ : producteur, consommateur et administration.

## Le problème
Parler le protocole Kafka avec livraison fiable et transactions est trop complexe à réécrire dans chaque langage.

## Ce que ça fait vraiment
Elle implémente le protocole : producteur idempotent et transactionnel, consommateur en groupe, administration, compression, SSL et SASL, métriques. Elle sert de base à des clients d'autres langages, dont confluent-kafka-python. Les files partagées (KIP-932) sont en préversion.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["configure + mklove"] --> SRC["src - client C"]
  CMK["CMakeLists.txt"] --> SRC
  SRC --> CPP["src-cpp - API C++"]
  NPB["nanopb + opentelemetry"] --> SRC
  TST["tests"] --> SRC
  SRC --> PKG["packaging"]
```

## Essayer
```bash
brew install librdkafka
apt install librdkafka-dev
vcpkg install librdkafka
./configure
make
sudo make install
```

## Coût et pièges
Gratuit ; le README annonce la licence BSD à deux clauses, non identifiée par GitHub. Il faut un broker Kafka. SSL, SASL et zstd dépendent de bibliothèques optionnelles. Le build CMake est expérimental et non pris en charge.

## Ce que ce n'est pas
Ce n'est pas Kafka ni un moteur de traitement de flux. Pas de sérialiseur Schema Registry intégré. Utiliser une version publiée, pas `master`.

## Alternatives
- cppkafka : surcouche C++ plus idiomatique, bâtie au-dessus.
- rust-rdkafka : si le projet est en Rust.

## Pour toi
À adopter via confluent-kafka-python pour tout pipeline Kafka : c'est le socle sous ce client, donc autant en connaître les réglages.

