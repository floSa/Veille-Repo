---
schema: 1
depot: LagradOst/QuickNovel
source_readme_sha: 421835560f1b9e1a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# LagradOst/QuickNovel

> **Application** Android sans publicité pour télécharger des romans et les lire en EPUB.

## Le problème
Lire des romans publiés sur de nombreux sites implique publicités et navigation dispersée.

## Ce que ça fait vraiment
Interroge des dizaines de sites de romans tiers, agrège les résultats, télécharge les textes et sert aussi de lecteur EPUB.

## Comment c'est branché
```mermaid
flowchart TD
  BG["build.gradle.kts"] --> LV["gradle/libs.versions.toml"]
  BG --> AB["app/build.gradle"]
  AB --> AS["app/src"]
  AB --> PG["proguard-rules.pro"]
  AS --> SITES["sites de romans tiers"]
```

## Essayer
Aucune commande documentée : installer l'APK depuis la page Releases.

## Coût et pièges
Gratuit. La légalité des contenus dépend des sources, et l'app renvoie cette responsabilité à l'utilisateur.

## Ce que ce n'est pas
N'héberge aucun contenu et ne garantit pas la disponibilité des sites. Le moissonnage casse quand un site change.

## Alternatives
non documenté

## Pour toi
À ignorer : loisir de lecture, avec des sources au statut juridique douteux, sans usage data.

