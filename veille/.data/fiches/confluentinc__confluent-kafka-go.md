---
schema: 1
depot: confluentinc/confluent-kafka-go
source_readme_sha: ff3b631dc9167099
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# confluentinc/confluent-kafka-go

> **Client Go** pour Apache Kafka et la plateforme Confluent, fondé sur librdkafka.

## Le problème
Écrire un client Kafka fiable demande de traiter de nombreux cas de reprise et de groupes de consommateurs. Le refaire par langage est source d'erreurs.

## Ce que ça fait vraiment
Enveloppe la bibliothèque C librdkafka via cgo et fournit producteur, consommateur équilibré et API d'administration.
Les sérialiseurs Avro, JSON et Protobuf valident les messages contre Schema Registry.
Des règles CEL et le chiffrement s'appliquent à la sérialisation.
Des binaires précompilés de librdkafka sont inclus.

## Comment c'est branché
```mermaid
flowchart TD
  PROD["kafka/producer.go"] --> GLUE["kafka/glue_rdkafka.h"]
  CONS["kafka/consumer.go"] --> GLUE
  GLUE --> VEN["librdkafka_vendor"]
  SER["serializing_producer.go"] --> SERDE["schemaregistry/serde"]
  SERDE --> SR["schemaregistry_client.go"]
  SR --> RULES["schemaregistry/rules"]
```

## Essayer
```bash
go get -u github.com/confluentinc/confluent-kafka-go/v2/kafka
go build ./...
```

## Coût et pièges
Il faut un broker Kafka, et Schema Registry pour la sérialisation validée. `CGO_ENABLED=0` est impossible. Les binaires fournis n'ont pas GSSAPI/Kerberos, et Alpine exige `-tags musl`. Le support commercial est chez Confluent.

## Ce que ce n'est pas
Ce n'est pas un client écrit en pur Go. Ce n'est pas un serveur Kafka. La compilation croisée et statique demande de l'attention à cause de glibc.

## Alternatives
Aucune alternative en Go nommée dans le README, seulement les clients Python et .NET du même éditeur.

## Pour toi
À retenir si un pipeline en Go doit parler à Kafka avec des schémas contrôlés ; en Python, le client frère `confluent-kafka-python` te concerne davantage.

