---
schema: 1
depot: DoctorWkt/acwj
source_readme_sha: d95ba88eaba09052
ecrite_le: 2026-12-19
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, licence à clauses commerciales]
verdict: surveiller
---

# DoctorWkt/acwj

> Journal en 64 étapes pour écrire un compilateur C qui se compile lui-même, pour curieux.

## Le problème
La théorie des compilateurs reste abstraite sans code qui tourne. Il manque un fil pratique, étape par étape.

## Ce que ça fait vraiment
Chaque partie (0 à 64) ajoute une fonctionnalité au compilateur : scanner, parseur, variables, fonctions, structures, préprocesseur, repli de constantes. Les dernières parties ajoutent un backend QBE puis un backend 6809. L'auteur a arrêté ce projet pour écrire un nouveau langage, alic.

## Comment c'est branché
```mermaid
flowchart TD
  A["C source"] --> B["main.c (pilote)"]
  B --> C["Scanner"]
  C --> D["Parser"]
  D --> E["Génération de code"]
  E --> F["QBE ou cg_arm.c"]
  F --> G["Assembleur et éditeur de liens"]
```

## Essayer
```bash
# Aucune commande documentée dans le README : lire les parties une à une
# (dossiers numérotés, p. ex. 63_QBE).
```

## Coût et pièges
Gratuit, aucune clé. Il faut un compilateur C et, pour la partie 63, l'outil QBE. Le code est en GPL3, les textes en CC BY-NC-SA 4.0 (usage non commercial).

## Ce que ce n'est pas
Pas un compilateur utilisable en production : il traite un sous-ensemble de C. Le dépôt n'est plus développé par son auteur. Chaque dossier est une version successive, pas un projet unique.

## Alternatives
Aucune alternative nommée dans le README (SubC de Nils M Holm est cité comme source d'idées).

## Pour toi
Surveiller : utile si tu veux comprendre ce qu'un compilateur fait, sans lien direct avec la data ou le MLOps.

