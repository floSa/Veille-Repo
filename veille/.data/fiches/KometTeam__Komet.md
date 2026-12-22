---
schema: 1
depot: KometTeam/Komet
source_readme_sha: 81d59f4b029b1f74
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS, matière insuffisante]
verdict: ignorer
---

# KometTeam/Komet

> **Client libre alternatif pour la messagerie MAX, sur mobile et bureau.**

## Le problème
Le client officiel MAX est fermé.

## Ce que ça fait vraiment
Application Flutter dont les écrans appellent des services qui dialoguent avec l'API MAX.
Le chiffrement s'appuie sur un module Rust.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> front["lib/frontend"]
  front --> core["lib/core"]
  core --> back["lib/backend/api.dart"]
  back --> models["lib/models"]
  core --> crypto["native/komet_crypto"]
```

## Essayer
```bash
flutter build linux --release
```

## Coût et pièges
Compte MAX nécessaire ; un client non officiel peut être bloqué par le service.
README en russe et très court.

## Ce que ce n'est pas
Pas une messagerie indépendante ni un produit de l'éditeur de MAX.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : client d'une messagerie précise, sans intérêt pour un profil data ou MLOps.

