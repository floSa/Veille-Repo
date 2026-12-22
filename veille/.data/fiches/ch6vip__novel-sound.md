---
schema: 1
depot: ch6vip/novel-sound
source_readme_sha: f0d59200b0567bfe
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# ch6vip/novel-sound

> **Application Android** et Windows pour lire, écouter et regarder romans, BD et séries chinoises.

## Le problème
Romans, livres audio, mini-séries et mangas sont éparpillés entre plusieurs applications.

## Ce que ça fait vraiment
Lecture en ligne ou import TXT et EPUB, synthèse vocale et livres audio.
Mini-séries et mangas avec reprise de progression, téléchargement hors ligne, étagère et sauvegarde WebDAV.
Du code C gère le déchiffrement et la vitesse audio.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> P["lib/pages"]
  P --> W["lib/widgets"]
  P --> S["lib/services"]
  S --> MD["lib/models"]
  S --> C["native/crypto_core"]
  S --> T["native/audio_tempo"]
  PB["prebuilt/core"] --> S
```

## Essayer
Aucune commande documentée dans le README : APK ou archive Windows à télécharger.

## Coût et pièges
Gratuit, mais les contenus en ligne dépendent de tiers et une inscription d'appareil chez eux est requise. Des filtres publicitaires peuvent la bloquer. Des bibliothèques précompilées sont embarquées.

## Ce que ce n'est pas
Pas un hébergeur d'œuvres ; les droits restent aux auteurs. La sauvegarde n'inclut ni les livres locaux ni le cache. Pas de version officielle Linux, iOS ou Mac.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : loisir en chinois dépendant d'une source tierce au statut incertain, sans usage professionnel.

