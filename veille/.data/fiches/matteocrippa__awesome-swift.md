---
schema: 1
depot: matteocrippa/awesome-swift
source_readme_sha: e526333e3a90a825
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# matteocrippa/awesome-swift

> **Liste organisée** de bibliothèques et ressources Swift, pour développeurs Apple.

## Le problème
Trouver une bibliothèque Swift adaptée demande de fouiller beaucoup de sources.

## Ce que ça fait vraiment
Classe des guides, outils et bibliothèques par catégorie, dont une section IA.
Le contenu se modifie dans `contents.json`, le README en étant la vue publiée.
Annonce 1 107 projets à sa mise à jour d'août 2026.

## Comment c'est branché
```mermaid
flowchart TD
  J["contents.json"] --> R["README.md"]
  R --> G["Guides"]
  R --> L["Libs"]
  L --> AI["AI"]
  L --> D["Data Management"]
  L --> N["Network"]
```

## Essayer
Aucune commande documentée : on parcourt le README.

## Coût et pièges
Gratuit, CC0. Une entrée listée n'est pas une entrée vérifiée ; contrôler l'activité de chaque projet.

## Ce que ce n'est pas
Pas un gestionnaire de paquets ni un comparatif.
Limité à l'écosystème Swift.

## Alternatives
- open-source-ios-apps : applications complètes plutôt que bibliothèques.
- awesome-macOS : logiciels pour macOS.

## Pour toi
À ignorer sauf projet d'inférence sur appareil Apple : Swift n'est pas ton écosystème.

