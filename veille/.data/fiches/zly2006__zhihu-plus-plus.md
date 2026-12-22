---
schema: 1
depot: zly2006/zhihu-plus-plus
source_readme_sha: e0f5913b82850a99
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, télémétrie, dépend d'un SaaS]
verdict: ignorer
---

# zly2006/zhihu-plus-plus

> **Client Zhihu sans publicité** pour Android et bureau, avec filtrage local des contenus.

## Le problème
L'application officielle impose publicités, contenus payants et un algorithme de recommandation non maîtrisé.

## Ce que ça fait vraiment
Recommandation exécutée localement, blocage par mots-clés, utilisateurs et sujets.
La version Full embarque ONNX pour un filtrage sémantique par embeddings sur l'appareil.
Code partagé en Kotlin Multiplatform, signature des requêtes en Rust, export en PDF et Markdown.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/ Android"] --> SH["shared/src"]
  DESK["desktopApp/"] --> SH
  SH --> DB["shared-local-db"]
  SH --> EMB["sentence_embeddings"]
  SH --> ZSE["rs-zse-sign"]
  EMB --> TOK["rs-hf-tokenizer"]
```

## Essayer
Aucune commande documentée ; des APK, un MSI, une AppImage et une version macOS sont proposés.

## Coût et pièges
Compte Zhihu nécessaire. La télémétrie (IP, identifiant haché) peut se désactiver.
Il imite l'API officielle et dépend d'une collecte : risque de blocage ou de non-respect des conditions.

## Ce que ce n'est pas
Pas un client officiel ; la version bureau est expérimentale.

## Alternatives
Hydrogen et Zhihu--, clients tiers cités par le README.

## Pour toi
Seul le filtrage par embeddings sur appareil mérite un coup d'œil ; le service visé ne te concerne probablement pas.

