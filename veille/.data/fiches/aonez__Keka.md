---
schema: 1
depot: aonez/Keka
source_readme_sha: 7cec7ac75a2ee61b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# aonez/Keka

> **Archiveur de fichiers pour macOS ; ce dépôt sert aux tickets, traductions et wiki.**

## Le problème
Compresser et chiffrer des fichiers dans des formats variés sur macOS demande un outil dédié.

## Ce que ça fait vraiment
L'application compresse dans de nombreux formats et chiffre les archives.
Le dépôt ne contient pas son code : traductions, binaires de compression et wiki.
Un script `convert` transforme les fichiers de traduction.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> TM["Translations-macOS"]
  TM --> CONV["convert"]
  CONV --> TST["test_convert.py"]
  TM --> TI["Translations-iOS"]
  RD --> BIN["Bin lzip, unar"]
```

## Essayer
Aucune commande documentée dans le README : téléchargement sur keka.io.

## Coût et pièges
Aucune licence déclarée au catalogue ; macOS uniquement.

## Ce que ce n'est pas
Pas un projet open source à modifier : le code de l'archiveur n'est pas publié ici.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire de bureau dont le dépôt n'apporte rien à un travail data.

