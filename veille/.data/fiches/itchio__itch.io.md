---
schema: 1
depot: itchio/itch.io
source_readme_sha: c5e686e53294ee06
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# itchio/itch.io

> **Documentation publique et suivi des problèmes de la plateforme de jeux itch.io.**

## Le problème
Créateurs et acheteurs ont besoin d'une référence et d'un endroit où signaler les bugs.

## Ce que ça fait vraiment
Les fichiers Markdown de `docs/` composent les pages d'itch.io/docs.
Ils couvrent créateurs, API, achats, comptes et mentions légales.
Le dépôt sert de suivi public des problèmes.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> DR["docs/README.md"]
  CT["CONTRIBUTING.md"] --> RD
  DR --> CR["docs/creators"]
  DR --> AP["docs/api"]
  DR --> GE["docs/general"]
  DR --> LG["docs/legal"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Dernier push en mai 2024 et 808 issues ouvertes.
Aucune licence déclarée : réutilisation du texte non autorisée par défaut.

## Ce que ce n'est pas
Pas le code source de la plateforme.
Le README ne contient qu'un titre.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : documentation d'une boutique de jeux, rien à en tirer pour la donnée ou l'IA.

