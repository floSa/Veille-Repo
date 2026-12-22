---
schema: 1
depot: GoogleCloudPlatform/php-docs-samples
source_readme_sha: 202e55ba368ebbed
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS, matière insuffisante]
verdict: ignorer
---

# GoogleCloudPlatform/php-docs-samples

> Exemples PHP d'appel aux services Google Cloud, pour développeurs PHP.

## Le problème
Démarrer un service cloud depuis PHP sans exemple exécutable fait perdre du temps sur l'authentification et les clients.

## Ce que ça fait vraiment
Un dossier par service (Spanner, Firestore, Storage, Pub/Sub, KMS, App Engine, Functions) contient des scripts courts et leurs tests, à copier dans une application.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> GAE["appengine/standard"]
  R --> SPA["spanner/src"]
  R --> SEC["secretmanager/src"]
  GAE --> FIR["firestore/src"]
  FUN["functions/helloworld_http"] --> PUB["pubsub/api"]
  SEC --> KMS["kms/src"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Code gratuit sous Apache-2.0 ; les services appelés sont facturés par Google. Il faut PHP, Composer et un projet Google Cloud.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque ni une application complète.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : en data, les exemples Python des mêmes services sont plus pertinents.

