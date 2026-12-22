---
schema: 1
depot: facebook/facebook-android-sdk
source_readme_sha: 8a5b9f86bbb75baf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dépend d'un SaaS, télémétrie]
verdict: ignorer
---

# facebook/facebook-android-sdk

> **SDK officiel** pour intégrer connexion, partage et mesure Facebook dans une application Android.

## Le problème
Brancher la connexion Facebook ou l'analyse publicitaire à la main oblige à gérer soi-même authentification et appels d'API.

## Ce que ça fait vraiment
Publie des modules Maven séparés : core, login, share, messenger, applinks et marketing, ou un paquet complet. Couvre connexion, partage, App Links, analytique, Graph API. L'authentification dans une WebView embarquée de l'application n'est plus prise en charge.

## Comment c'est branché
```mermaid
flowchart TD
  AGG["facebook - SDK complet"] --> LOGIN["facebook-login"]
  AGG --> SHARE["facebook-share"]
  LOGIN --> COMMON["facebook-common"]
  SHARE --> COMMON
  MSG["facebook-messenger"] --> COMMON
  COMMON --> CORE["facebook-core"]
  SAMP["samples/FBLoginSample"] --> AGG
```

## Essayer
Aucune commande shell. Dans `app/build.gradle` :
```gradle
implementation 'com.facebook.android:facebook-login:latest.release'
```

## Coût et pièges
Gratuit, avec compte développeur Meta et conditions de plateforme. Le besoin réel est Android et Gradle. Initialiser uniquement dans le processus principal. `latest.release` rend les builds non reproductibles.

## Ce que ce n'est pas
Ce n'est pas du code libre au sens usuel : licence Facebook Platform. L'intégrer partage des données d'usage avec Facebook, et l'éditeur de l'application doit obtenir le consentement des utilisateurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Rien pour un profil data ou MLOps : c'est du développement mobile lié à une plateforme publicitaire.

