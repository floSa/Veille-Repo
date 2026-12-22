---
schema: 1
depot: TRaSH-Guides/Guides
source_readme_sha: ae9b0af2abd8d66b
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# TRaSH-Guides/Guides

> **Guides de configuration de Radarr, Sonarr et outils média, pour serveurs domestiques.**

## Le problème
Régler profils de qualité, clients de téléchargement et arborescence d'un serveur média est confus.

## Ce que ça fait vraiment
Il documente Radarr, Sonarr, Prowlarr, clients de téléchargement et serveurs média.
Il décrit une structure de dossiers compatible avec les liens durs.
Des définitions JSON réutilisables sont fournies, avec des schémas.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> SITE["docs/index.md"]
  SITE --> RAD["docs/Radarr"]
  SITE --> SON["docs/Sonarr"]
  SITE --> FOLD["File-and-Folder-Structure"]
  SCH["schemas/specs"] -.-> JSON["docs/json/radarr"]
  SITE --> JSON
```

## Essayer
Aucune commande documentée : consulter trash-guides.info.

## Coût et pièges
Gratuit ; le support passe par Discord et non par les issues.

## Ce que ce n'est pas
Pas un logiciel et pas une source de contenu média. La légalité des téléchargements reste à ta charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, c'est un loisir de serveur domestique sans lien avec ton métier.

