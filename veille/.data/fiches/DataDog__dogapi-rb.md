---
schema: 1
depot: DataDog/dogapi-rb
source_readme_sha: 97cf3ca56aa1ee90
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API, compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# DataDog/dogapi-rb

> **Client Ruby** de l'API Datadog pour envoyer événements, métriques et tags.

## Le problème
Appeler l'API HTTP brute impose de gérer soi-même authentification et formats.

## Ce que ça fait vraiment
Envoie événements et points de métriques, seuls ou par lots, avec hôte, type et tags.
Pose des tags d'hôte et relit des points par requête.
L'URL d'API se configure, la variable `DATADOG_HOST` étant prioritaire.
Une façade route vers les modules v1 ou v2 ; un hook Capistrano est fourni.

## Comment c'est branché
```mermaid
flowchart TD
A1["lib/dogapi.rb"] --> A2["facade.rb"]
A2 --> B1["v1.rb"]
A2 --> B5["v2.rb"]
B1 --> B4["v1/metric.rb"]
B1 --> A3["common.rb"]
C1["capistrano/datadog.rb"] --> A1
```

## Essayer
```bash
gem install dogapi
```

## Coût et pièges
Compte Datadog payant à l'usage, clé d'API et parfois clé d'application ; Ruby 1.9.3 ou plus.
Les versions de Ruby en fin de vie n'ont pas forcément les nouveaux points d'accès.

## Ce que ce n'est pas
Pas une couverture complète de l'API.
Pas un agent de collecte.

## Alternatives
- DataDog/datadog-api-client-ruby : client généré qui expose tous les points d'accès.

## Pour toi
Ignorer au profit du client généré que le README indique, seul à couvrir toute l'API.

