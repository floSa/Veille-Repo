---
schema: 1
depot: CoolDude2349/Offline-HTML-Games-Pack
source_readme_sha: 0717edfec6a75d62
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# CoolDude2349/Offline-HTML-Games-Pack

> **Collection de jeux web** hors ligne, chacun en un seul fichier HTML.

## Le problème
Jouer à de petits jeux web sans connexion ni installation.

## Ce que ça fait vraiment
Rassemble les jeux dans `offline/`, convertis en fichiers autonomes par les outils de `inline-tools/`.
`single-file.html` et `file-input.html` servent à les ouvrir.
Des notes pour Chromebook figurent dans `methods/`.

## Comment c'est branché
```mermaid
flowchart TD
  A["convertfilestodatauris.py"] --> B["full_inliner.html"]
  B --> C["html-to-offline.html"]
  C --> D["offline/ jeux"]
  E["single-file.html"] --> D
  F["file-input.html"] --> D
```

## Essayer
Aucune commande documentée : télécharger le ZIP depuis le bouton Code ou cloner le dépôt.

## Coût et pièges
Gratuit, mais l'inclusion en un fichier alourdit le téléchargement.
Aucune licence déclarée, alors que les jeux viennent probablement d'auteurs tiers (non documenté).

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu ni un projet dont les droits sont établis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car ce sont des jeux sans droits clairs et sans intérêt métier.

