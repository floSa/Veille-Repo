---
schema: 1
depot: firebase/quickstart-android
source_readme_sha: 44a0d00648d16a68
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# firebase/quickstart-android

> **Exemples Android, un par API Firebase, pour développeurs qui découvrent la plateforme.**

## Le problème
Brancher un service Firebase dans une app Android demande de connaître la configuration et les appels de chaque SDK.
Sans exemple exécutable, on tâtonne dans la documentation.

## Ce que ça fait vraiment
Une collection de projets Android Studio indépendants : Auth, Firestore, Realtime Database, Storage, Cloud Messaging, Cloud Functions, Firebase AI Logic, Crashlytics, Remote Config, etc.
Chaque exemple tourne sur appareil ou émulateur, une fois ajouté à un projet Firebase.
Un `mock-google-services.json` permet de compiler sans projet réel.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> AUTH["auth/app"]
  SET --> FS["firestore/app"]
  SET --> MSG["messaging/app"]
  SET --> AI["firebase-ai/app"]
  MOCK["mock-google-services.json"] --> AUTH
  LINT["internal/lint"] --> AUTH
```

## Essayer
Aucune commande documentée dans le README : ouvrir un exemple dans Android Studio, copier `google-services.json` dans son dossier `app/`, puis lancer.

## Coût et pièges
Compte Firebase et fichier `google-services.json` obligatoires, avec le `applicationId` exact de l'exemple comme nom de paquet.
Certains services peuvent être facturés au-delà du palier gratuit ; tarifs non documentés dans le README.

## Ce que ce n'est pas
Pas une bibliothèque ni un modèle d'application complète : ce sont des démonstrations isolées.
Aucune portabilité hors Firebase.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un profil data / IA / MLOps : utile seulement si tu dois intégrer Firebase AI Logic dans une app Android.

