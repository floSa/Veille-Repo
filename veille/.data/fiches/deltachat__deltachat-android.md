---
schema: 1
depot: deltachat/deltachat-android
source_readme_sha: 9fea17d5d8a1b085
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante, licence copyleft]
verdict: ignorer
---

# deltachat/deltachat-android

> **Client** Android de la messagerie Delta Chat.

## Le problème
Non détaillé dans le README : disposer de Delta Chat sur Android.

## Ce que ça fait vraiment
Interface Android qui appelle la bibliothèque cœur Chatmail par un pont JNI. Deux variantes de construction, Google Play et libre.

## Comment c'est branché
```mermaid
flowchart TD
  B["build.gradle"] --> M["src/main"]
  GP["src/gplay"] --> M
  F["src/foss"] --> M
  M --> J["jni/dc_wrapper.c"]
  J --> C["bibliothèque Chatmail"]
  S["scripts"] --> B
```

## Essayer
Aucune commande documentée : voir BUILDING.md ou get.delta.chat.

## Coût et pièges
non documenté

## Ce que ce n'est pas
Ne contient pas le cœur de messagerie, qui est dans un autre dépôt. Ne concerne qu'Android.

## Alternatives
non documenté

## Pour toi
À ignorer : application de messagerie grand public, sans usage data ou MLOps.

