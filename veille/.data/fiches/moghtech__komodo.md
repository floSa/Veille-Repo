---
schema: 1
depot: moghtech/komodo
source_readme_sha: 59a871c5feb62239
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# moghtech/komodo

> **Outil de construction et déploiement de logiciels sur de nombreux serveurs.**

## Le problème
Déployer des conteneurs sur plusieurs machines à la main n'est ni traçable ni automatisable.

## Ce que ça fait vraiment
Un coeur en Rust avec interface web et API pilote des agents `periphery` sur chaque serveur, pour construire, déployer et gérer des piles compose. CLI et clients Rust et TypeScript.

## Comment c'est branché
```mermaid
flowchart TD
  FE["frontend"] --> CORE["bin/core"]
  CLI["bin/cli"] --> CORE
  SDK["client/core"] --> CORE
  CORE --> PER["bin/periphery"]
  CORE --> LIB["lib"]
  PER --> LIB
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux docs et à une démo en ligne.

## Coût et pièges
Gratuit sous GPL-3.0, sans garantie. Un agent est à installer sur chaque serveur.

## Ce que ce n'est pas
Pas un orchestrateur type Kubernetes d'après le README. Il ne fournit pas les serveurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Option pour déployer des services de modèles sur quelques machines GPU sans monter Kubernetes.

