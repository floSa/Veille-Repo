---
schema: 1
depot: hackclub/hcb
source_readme_sha: 0a1a12ebf66af85e
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# hackclub/hcb

> **Plateforme de parrainage fiscal** pour hackathons et clubs lycéens, exploitée par Hack Club.

## Le problème
De petits groupes ont besoin de recevoir et dépenser de l'argent sans créer leur propre association.

## Ce que ça fait vraiment
Application Ruby on Rails qui gère les fonds affectés de chaque organisation : virements, cartes, transactions.
Les contrôleurs délèguent aux services et modèles adossés à PostgreSQL, avec des vues ERB.
Hack Club s'en sert pour son propre programme.

## Comment c'est branché
```mermaid
flowchart TD
  CTRL["app/controllers"] --> VIEWS["app/views"]
  VIEWS --> JS["app/javascript"]
  CTRL --> SRV["app/services"]
  SRV --> MOD["app/models"]
  MOD --> DB["db/schema.rb"]
  CONF["config/initializers"] --> SRV
  SPEC["spec RSpec"] --> MOD
```

## Essayer
Aucune commande dans le README : l'environnement de développement (Codespaces, Docker ou natif) est décrit dans la documentation.

## Coût et pièges
Licence AGPL-3.0 : héberger une version modifiée oblige à en publier le code.
Il faut Ruby et des intégrations financières tierces.

## Ce que ce n'est pas
Ce n'est pas un logiciel de comptabilité générique.
Le code ne donne pas le statut 501(c)(3), qui est celui de Hack Club.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est une application financière associative sans composante data ou IA documentée.

