---
schema: 1
depot: bggRGjQaUbCoE/PiliPlus
source_readme_sha: 4794425b34a389d1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# bggRGjQaUbCoE/PiliPlus

> **Client tiers Bilibili** en Flutter pour mobile et bureau, destiné aux spectateurs sinophones.

## Le problème
L'auteur veut une expérience différente du client officiel, avec plus de réglages.

## Ce que ça fait vraiment
Vidéos, direct, danmaku, sous-titres, lecture hors ligne, DLNA, multi-comptes, SponsorBlock.
Appelle les API REST et gRPC de Bilibili, avec lecteur personnalisé.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.dart"] --> R["app_pages.dart"]
  R --> P["pages"]
  P --> H["http/init.dart"]
  P --> G["grpc_req.dart"]
  H --> B["services Bilibili"]
  G --> B
  P --> V["pl_player"]
  P --> A["account_mgr.dart"]
```

## Essayer
Aucune commande documentée : télécharger depuis les Releases ou compiler localement.

## Coût et pièges
GPL-3.0. Compte Bilibili pour les fonctions personnelles. L'auteur dit : apprentissage et test, à supprimer sous 24 heures.

## Ce que ce n'est pas
Pas une application officielle ; la haute définition n'est pas déverrouillée.
Dépend d'API non garanties.

## Alternatives
- guozhigq/pilipala : le projet d'origine.
- orz12/PiliPalaX : le projet amont.

## Pour toi
À ignorer : client de loisir sur API non officielle, sans intérêt data ou IA.

