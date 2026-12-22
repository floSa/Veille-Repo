---
schema: 1
depot: bluesky-social/atproto
source_readme_sha: d68706cf85a604b9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# bluesky-social/atproto

> **Implémentation de référence** en TypeScript du protocole social décentralisé AT de Bluesky.

## Le problème
Les réseaux sociaux fermés enferment clients et flux tiers.
Implémenter un protocole fédéré sans référence est long.

## Ce que ça fait vraiment
Publie des paquets npm @atproto : SDK typé lex, OAuth, identité, signature, dépôts, firehose.
Contient les services PDS, AppView bsky, bsync et la modération ozone.
Les schémas Lexicon en JSON décrivent les API.

## Comment c'est branché
```mermaid
flowchart TD
  LX["lexicons"] --> SDK["packages/lex"]
  SDK --> PDS["packages/pds"]
  SDK --> BSKY["packages/bsky"]
  SDK --> OZ["packages/ozone"]
  OA["packages/oauth"] --> PDS
  PDS --> S["services/pds"]
  BSKY --> SB["services/bsky"]
```

## Essayer
Aucune commande documentée dans le README : voir CONTRIBUTING.md et les README des paquets.

## Coût et pièges
Gratuit. L'AppView de test utilise PostgreSQL.
La couche de données de production de Bluesky n'est pas publiée.

## Ce que ce n'est pas
Pas l'application Bluesky (dépôt social-app) ni le code Go (indigo).
Les lexiques app.bsky copiés ici peuvent être périmés.

## Alternatives
bluesky-social/pds : pour simplement héberger son serveur de données.
bluesky-social/indigo : l'implémentation en Go.

## Pour toi
Surveiller : le firehose public est une source de données intéressante pour des projets NLP ou de flux, sans urgence.

