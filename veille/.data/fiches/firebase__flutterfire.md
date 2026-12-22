---
schema: 1
depot: firebase/flutterfire
source_readme_sha: d8c96c4bd3260b2a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# firebase/flutterfire

> **Plugins Flutter officiels donnant accès aux services Firebase, pour développeurs d'applications multiplateformes.**

## Le problème
Appeler Firebase depuis Flutter obligerait à écrire soi-même un pont vers chaque SDK natif.
Le travail serait à refaire par plateforme.

## Ce que ça fait vraiment
Un monorepo d'un plugin par produit : Auth, Firestore, Realtime Database, Storage, Messaging, Functions, Analytics, Crashlytics, Remote Config, Data Connect.
Chaque plugin relaie appels et résultats vers l'implémentation native.
Android et iOS sont couverts, le web selon le produit, macOS en bêta, Windows seulement pour le développement.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application Flutter"] --> CORE["firebase_core"]
  APP --> AUTH["firebase_auth"]
  APP --> FS["cloud_firestore"]
  APP --> AI["firebase_ai"]
  FS --> STR["QuerySnapshotsStreamHandler"]
  AUTH --> FB["Services Firebase"]
  FS --> FB
  AI --> FB
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation d'ajout de Firebase à une app Flutter et à un codelab.

## Coût et pièges
Projet Firebase obligatoire, facturation selon l'usage au-delà du palier gratuit.
La production sur Windows n'est pas prise en charge.

## Ce que ce n'est pas
Pas un backend autonome ni auto-hébergeable : tout part chez Google.
Firebase UI et l'ODM Firestore vivent dans d'autres dépôts.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer côté data / IA / MLOps : le seul intérêt est d'appeler Firebase AI depuis une app Flutter.

