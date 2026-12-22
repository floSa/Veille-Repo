---
schema: 1
depot: kknifer7/FreeBox
source_readme_sha: 93e7c360e8fcb91f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# kknifer7/FreeBox

> **Lecteur** vidéo de bureau compatible TVBox, avec audit des sources, documenté en chinois.

## Le problème
L'écosystème TVBox est pensé pour Android.
Sur PC, il faut sinon un émulateur, lent et limité.

## Ce que ça fait vraiment
Lit des sources importées (jar, js) ou des sources TVBox relayées par l'application mobile 影视-K via le réseau local.
Audite chaque site d'une source et signale ceux qui ne répondent pas, avec la raison.
Gère direct, sous-titres, danmaku, filtrage publicitaire et les lecteurs VLC et mpv.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle"] --> BG["build.gradle"]
  BG --> SM["src/main"]
  ST["src/test"] --> SM
  BG --> WX["resources/wix (MSI)"]
  BG --> AI["resources/appimagetool"]
  UP["upgrade-config.json"] --> SM
```

## Essayer
Aucune commande documentée. Télécharger l'installateur dans les Releases, puis installer un lecteur pris en charge.

## Coût et pièges
Gratuit. Aucun contenu inclus : les sources viennent de tiers, avec un risque juridique que la licence laisse à l'utilisateur.
Un complément de licence s'ajoute à la GPL-3.0 et prévaut en cas de conflit.

## Ce que ce n'est pas
Pas un service de streaming.
Les sources jar de TVBox ne tournent pas sur PC sans l'application Android associée.

## Alternatives
- kknifer7/TV-K : application Android compagne, plutôt un complément.

## Pour toi
À ignorer : lecteur multimédia grand public dépendant de sources au statut incertain, sans usage data.

