---
schema: 1
depot: verback2308/Opaline
source_readme_sha: a0019dcd87c72214
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# verback2308/Opaline

> **Client YouTube natif sans publicité pour appareils iOS 12 et plus.**

## Le problème
L'application officielle ne tourne plus sur les vieux appareils, et le navigateur plafonne à une qualité faible.

## Ce que ça fait vraiment
Lit jusqu'en 1080p60 (2K/4K sur matériel AV1), Shorts, téléchargement hors ligne, audio en arrière-plan, PiP, SponsorBlock et sous-titres. Écrit en UIKit sans dépendance externe. Un serveur auxiliaire résout les défis JavaScript de YouTube pour certaines vidéos.

## Comment c'est branché
```mermaid
flowchart TD
  APD["AppDelegate.swift"] --> MTB["MainTabBarController.swift"]
  MTB --> HVC["HomeViewController.swift"]
  HVC --> WVC["WatchViewController.swift"]
  HVC --> INN["InnertubeClient.swift"]
  WVC --> PFA["PlaybackFacade.swift"]
  PFA --> HLS["HLSGenerator.swift"]
  WVC --> DL["VideoDownloader.swift"]
```

## Essayer
```bash
git clone https://github.com/verback2308/Opaline.git
cd Opaline
cp Config/Local.xcconfig.example Config/Local.xcconfig
./make_ipa.sh
```

## Coût et pièges
Installation par sideloading ou dépôt de paquets sur appareil débridé. Le serveur auxiliaire reçoit l'ID de la vidéo ; son code n'est pas encore publié. Sans lui, doublages et vidéos enfants sont indisponibles.

## Ce que ce n'est pas
Pas affilié à YouTube ni Google. Les commentaires sont en lecture seule. Repose sur une API interne qui peut changer sans préavis.

## Alternatives
- Joeviocoe/Opaline : portage tiers pour iOS 9.3 sur armv7, non maintenu par l'auteur.

## Pour toi
À ignorer : application grand public pour vieux matériel Apple, hors de ton champ.

