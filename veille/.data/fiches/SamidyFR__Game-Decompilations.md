---
schema: 1
depot: SamidyFR/Game-Decompilations
source_readme_sha: e95a47aa1f9bd91e
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# SamidyFR/Game-Decompilations

> **Liste alphabétique de projets de décompilation de jeux vidéo, pour curieux et moddeurs.**

## Le problème
Les projets de décompilation sont dispersés. Savoir s'il en existe un pour un jeu donné demande de chercher partout.

## Ce que ça fait vraiment
Un long README de liens classés par ordre alphabétique vers des dépôts externes.
Une page `index.html` présente la même liste.
Les contributions passent par `CONTRIBUTING.md`, et certaines entrées sont marquées d'un avertissement.

## Comment c'est branché
```mermaid
flowchart TD
  CT["CONTRIBUTING.md"] --> R["README.md - liste"]
  C["CREDITS.md"] --> R
  R --> EXT["Dépôts externes de décompilation"]
  R --> I["index.html"]
  S["style.css"] --> I
```

## Essayer
Aucune commande documentée : on consulte la liste avec Ctrl+F.

## Coût et pièges
Gratuit. Certaines décompilations sont inachevées et à vérifier avant téléchargement.

## Ce que ce n'est pas
Ce n'est pas une source de jeux ni de code vérifié. La liste est en cours, avec des manques et des doublons. Le statut légal de chaque projet n'est pas documenté.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est un annuaire de loisir sans usage pour la data, l'IA ou le MLOps.

