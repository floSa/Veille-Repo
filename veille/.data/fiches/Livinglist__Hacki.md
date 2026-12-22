---
schema: 1
depot: Livinglist/Hacki
source_readme_sha: 8390cc38c8d934e9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Livinglist/Hacki

> **Client Hacker News** en Flutter, pour lire et commenter depuis un téléphone ou une tablette.

## Le problème
Le site Hacker News est peu confortable sur mobile : contexte perdu dans les fils et réponses faciles à manquer.

## Ce que ça fait vraiment
Connexion au compte, favoris, recherche globale et dans un fil.
Remontée vers les commentaires parents, notification des nouveaux commentaires et réponses, mode hors ligne.
Vote, réponse, filtrage, sondages, thème sombre ; widgets et synchronisation sur iOS seulement.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> R["config/router.dart"]
  R --> S["lib/screens"]
  S --> B["stories_bloc.dart"]
  B --> REP["hacker_news_repository.dart"]
  S --> C["lib/cubits"]
  C --> DB["sembast_repository.dart"]
  REP --> D["cache_interceptor.dart"]
  W["StoryWidget.swift"] --> REP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit ; un compte Hacker News n'est nécessaire que pour voter et répondre. Plusieurs fonctions sont réservées à iOS.

## Ce que ce n'est pas
Pas un agrégateur multi-sources ni un outil de veille automatisée : un lecteur d'un seul site.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Confort de lecture pour ta veille sur mobile si tu suis Hacker News, mais rien à intégrer dans un projet data.

