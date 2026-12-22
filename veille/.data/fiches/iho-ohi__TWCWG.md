---
schema: 1
depot: iho-ohi/TWCWG
source_readme_sha: 525d91a34a4c60a4
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# iho-ohi/TWCWG

> **Documents de travail de l'OHI** sur les normes de niveaux d'eau et courants marins.

## Le problème
Rédiger les spécifications S-104 et S-111 demande de partager brouillons, fichiers et remarques.

## Ce que ça fait vraiment
Rassemble les éditions en cours, catalogues d'entités, schémas XSD et échantillons.
Contient des règles de représentation et des contrôles de validation S-158.
Suit les problèmes liés à S-104 et S-111.

## Comment c'est branché
```mermaid
flowchart TD
  D104["S-104/Documents"] --> FC104["FeatureCatalogue 104"]
  D111["S-111/Documents"] --> FC111["FeatureCatalogue 111"]
  FC104 --> SCH["resources/schemas"]
  FC111 --> SCH
  SCH --> SMP["samples"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Versions de travail non officielles. Aucune licence déclarée.

## Ce que ce n'est pas
Ce ne sont pas les normes publiées par l'OHI.
Ce n'est pas un logiciel.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : normalisation hydrographique de niche, sans usage data général.

