---
schema: 1
depot: pounat/absorb
source_readme_sha: 7011021858d6ae73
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

# pounat/absorb

> **Client mobile audiobookshelf à cartes, pour écouter ses livres audio et podcasts auto-hébergés.**

## Le problème
Un serveur de livres audio personnel a besoin d'un client mobile confortable, hors ligne et utilisable en voiture.

## Ce que ça fait vraiment
Se connecte à un serveur audiobookshelf, synchronise la progression et télécharge pour l'écoute hors ligne.
Offre égaliseur, minuterie de sommeil, chapitres, Android Auto, CarPlay et Chromecast.
Gère plusieurs comptes, OIDC et l'administration du serveur.

## Comment c'est branché
```mermaid
flowchart TD
  MN["lib/main.dart"] --> SCR["lib/screens"]
  SCR --> SVC["lib/services"]
  SVC --> AS["packages/audio_service"]
  SVC --> CC["packages/flutter_chrome_cast"]
  SVC --> WH["packages/whisper_ggml_plus"]
  AS --> AND["android/app"]
```

## Essayer
Aucune commande documentée : installer via Google Play, App Store, TestFlight ou les APK des versions GitHub.

## Coût et pièges
Gratuit, mais il faut son propre serveur audiobookshelf. Android 7 ou iOS 16 au minimum. La version GitHub exige d'activer les sources inconnues pour Android Auto.

## Ce que ce n'est pas
Ce n'est pas un serveur ni un catalogue de livres. Certaines fonctions restent propres à Android. L'auteur indique développer avec l'aide d'une IA, chaque changement étant relu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est un client d'écoute personnel, sans lien avec la data ou le MLOps.

