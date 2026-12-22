---
schema: 1
depot: SaeedDev94/Xray
source_readme_sha: 9f484b35ff365bb8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# SaeedDev94/Xray

> **Client Android graphique pour le moteur de proxy Xray-core.**

## Le problème
Xray-core s'utilise par fichiers de configuration, peu pratiques sur un téléphone.

## Ce que ça fait vraiment
Stocke profils et liens dans une base Room et génère la configuration.
Un service VPN Android la confie à la bibliothèque Go XrayCore et à du code natif JNI.
Des APK sont publiés par architecture.

## Comment c'est branché
```mermaid
flowchart TD
  ACT["MainActivity"] --> REPO["ProfileRepository"]
  REPO --> DB["XrayDatabase"]
  ACT --> HLP["ConfigHelper"]
  HLP --> SVC["TProxyService.kt"]
  SVC --> LIB["lib/core.go"]
  SVC --> JNI["app/src/main/jni"]
```

## Essayer
Aucune commande documentée dans le README ; télécharger l'APK correspondant à l'architecture.

## Coût et pièges
Gratuit, mais il faut un serveur Xray à soi ou fourni par un tiers.

## Ce que ce n'est pas
Pas un service VPN : aucun serveur n'est fourni.
Le README ne documente presque rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : client réseau mobile, hors de ton champ.

