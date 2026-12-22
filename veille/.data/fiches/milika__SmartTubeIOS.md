---
schema: 1
depot: milika/SmartTubeIOS
source_readme_sha: dbd765ace0b0ffa5
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# milika/SmartTubeIOS

> **Client YouTube natif sans publicité pour iPhone, iPad, Mac et Apple TV.**

## Le problème
L'application YouTube impose publicités et séquences sponsorisées.
Le client SmartTube d'origine n'existe que sur Android.

## Ce que ça fait vraiment
Lecture jusqu'à 8K, SponsorBlock, titres DeArrow, connexion Google, abonnements locaux, téléchargements et synchro iCloud.
Un paquet Swift porte l'API InnerTube et les vues, un projet Xcode les cibles.

## Comment c'est branché
```mermaid
flowchart TD
  ITA["InnerTubeAPI.swift"] --> SVC["Services"]
  SB["SponsorBlockService.swift"] --> VM["PlaybackViewModel"]
  SVC --> VM
  VM --> VIEWS["Views"]
  ENT["AppEntry.swift"] --> VIEWS
  SHARE["ShareExtension"] --> ENT
```

## Essayer
```bash
git clone https://github.com/milika/SmartTubeIOS
cd SmartTubeIOS
open SmartTube.xcworkspace
```

## Coût et pièges
Identifiant d'équipe Apple et fichier Firebase `GoogleService-Info.plist` requis ; Firebase sert aux analyses et plantages.
L'usage d'une API non officielle peut casser et contrevenir aux conditions de YouTube.

## Ce que ce n'est pas
Pas une application officielle ni disponible clé en main sur l'App Store d'après le README.

## Alternatives
Aucune nommée dans le README ; SmartTube Android est cité comme inspiration.

## Pour toi
À ignorer : divertissement sur matériel Apple, sans intérêt data.

