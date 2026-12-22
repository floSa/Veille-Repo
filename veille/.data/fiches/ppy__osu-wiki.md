---
schema: 1
depot: ppy/osu-wiki
source_readme_sha: 8df8e7941ec9651a
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# ppy/osu-wiki

> Sources du wiki du jeu de rythme osu!, rédigé et maintenu pour ses joueurs et créateurs.

## Le problème
Règles, modes de jeu, guides de création et actualités doivent rester à jour et accessibles au même endroit.

## Ce que ça fait vraiment
Héberge les articles sur les beatmaps, le gameplay, le client, la communauté et l'aide.
Contient aussi les actualités, concours et notes de version.
Le contenu est publié sur le site du wiki ; le code de rendu n'a pas été examiné.

## Comment c'est branché
Schéma simplifié d'après la structure du dépôt.
```mermaid
flowchart TD
  BM["wiki/Beatmap"] --> SITE["osu! Wiki Site"]
  GP["wiki/Gameplay"] --> SITE
  CL["wiki/Client"] --> SITE
  GU["wiki/Guides"] --> SITE
  NEWS["news"] --> SITE
  LECT["Lecteur"] --> SITE
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Rien à installer pour lire. Vérifier la licence avant de réutiliser des textes ou images.

## Ce que ce n'est pas
Ce n'est ni le jeu ni son code, et ce n'est pas un jeu de données préparé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : documentation d'un jeu, à retenir seulement si tu cherches un corpus Markdown multilingue, sous réserve de licence.

