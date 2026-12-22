---
schema: 1
depot: softwaremill/elasticmq
source_readme_sha: 1a550842ffa62e04
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: adopter
---

# softwaremill/elasticmq

> **File de messages en mémoire** compatible Amazon SQS, pour tester et développer en local.

## Le problème
Tester un code qui utilise SQS oblige à passer par AWS, avec identifiants, réseau et facture.

## Ce que ça fait vraiment
Implémente une partie de l'API REST de SQS : files FIFO, délais, visibilité, files de rebut.
Fonctionne seul, sous Docker ou embarqué dans une application JVM.
Persistance optionnelle en fichier de configuration ou base H2.
Interface web de suivi et point de santé `/health`.

## Comment c'est branché
```mermaid
flowchart TD
  D4["docker-compose.yaml"] --> D2["native-server"]
  D4 --> UI["ui/app"]
  D2 --> B1["rest/rest-sqs"]
  UI --> B1
  B1 --> A1["core"]
  C3["persistence-sql"] --> C1["persistence-core"]
  C1 --> A1
```

## Essayer
```bash
docker compose up
# API sur le port 9324, interface sur http://localhost:3000
```

## Coût et pièges
Gratuit (Apache-2.0). Sans persistance activée, les messages disparaissent au redémarrage.
L'URL des files dépend de `node-address` ; l'interface pointée sur un vrai AWS génère des appels facturés.

## Ce que ce n'est pas
Pas toute l'API SQS, seulement un sous-ensemble.
Pas de réplication documentée, et un message peut être livré deux fois.

## Alternatives
- Amazon SQS : le service géré, pour la production dans AWS.

## Pour toi
Adopter pour les tests de pipelines qui consomment SQS : boto3 suffit à pointer dessus, sans compte AWS.

