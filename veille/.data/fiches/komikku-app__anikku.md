---
schema: 1
depot: komikku-app/anikku
source_readme_sha: e3595f2770b29a74
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# komikku-app/anikku

> **Lecteur d'anime** Android dérivé d'Aniyomi, avec bibliothèque, suivi et extensions de sources.

## Le problème
Suivre des séries sur plusieurs sources demande de jongler entre applications et listes.

## Ce que ça fait vraiment
Il lit les vidéos avec un lecteur fondé sur mpv, organise la bibliothèque et propose des recommandations.
Il synchronise avec MyAnimeList, AniList et d'autres, et sauvegarde entre appareils.
Il fonctionne aussi sur Android TV et Fire TV.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> PC["presentation-core"]
  APP --> DOM["domain/src"]
  DOM --> DATA["data/src"]
  DOM --> API["source-api"]
  LOC["source-local"] --> API
  APP --> I18N["i18n"]
```

## Essayer
Aucune commande documentée : télécharger l'APK depuis les Releases.

## Coût et pièges
Gratuit, Android 8 minimum. Le contenu vient d'extensions de sources tierces, dont la légalité dépend de l'usage.

## Ce que ce n'est pas
L'application n'héberge aucun contenu et n'est affiliée à aucun fournisseur.

## Alternatives
- Aniyomi : le projet d'origine, à préférer pour rester sur la base.

## Pour toi
À ignorer, car c'est une application de loisir sans lien avec la data ou l'IA.

