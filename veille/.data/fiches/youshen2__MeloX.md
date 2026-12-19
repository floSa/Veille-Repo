---
schema: 1
depot: youshen2/MeloX
source_readme_sha: af0644373e5b3f13
ecrite_le: 2026-12-19
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, licence à clauses commerciales, dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# youshen2/MeloX

> Lecteur SwiftUI non officiel de NetEase Cloud Music pour iPhone, iPad, Mac et Apple Watch.

## Le problème
Le client officiel n'offre pas l'interface native, les paroles animées ni l'égaliseur que cherche l'auteur.

## Ce que ça fait vraiment
Client natif qui appelle directement l'API de NetEase : recherche, playlists, téléchargements, paroles mot à mot, égaliseur 10 bandes, automix par modèle Core ML (BeatNet). Version Apple Watch encore en développement.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    A["MeloX iOS"] --> N["Core/Networking"]
    D["MeloXDesktop Mac"] --> N
    W["MeloXWatch"] --> N
    N --> Y["API NetEase"]
    A --> P["Core/Playback AutoMix"]
```

## Essayer
```bash
git clone https://github.com/youshen2/MeloX.git MeloX
cd MeloX
open MeloX.xcodeproj
```

## Coût et pièges
Xcode 27.1 et iOS 26 requis ; un compte Apple Developer pour un appareil réel. Interfaces non garanties par NetEase. Le module de paroles PV est sous licence non commerciale, distincte de la GPL.

## Ce que ce n'est pas
Pas un contournement de paywall ou de région. Pas affilié à NetEase. Le README demande de supprimer le téléchargement sous 24 h, formule à lire avec prudence.

## Alternatives
Aucune alternative nommée ; YesPlayMusic est cité comme référence.

## Pour toi
À ignorer : lecteur de musique Apple lié à un service chinois, sans lien avec le travail data ou IA.

