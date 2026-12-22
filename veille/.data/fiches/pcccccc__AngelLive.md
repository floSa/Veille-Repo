---
schema: 1
depot: pcccccc/AngelLive
source_readme_sha: adbb3e54b9a595a5
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# pcccccc/AngelLive

> **Lecteur de streams** en direct pour iOS, macOS et tvOS, d'audience sinophone.

## Le problème
Suivre des diffusions en direct sur appareils Apple demande sinon de jongler entre les applications, en particulier sur Apple TV.

## Ce que ça fait vraiment
Trois applications SwiftUI partagent un cœur commun, `AngelLiveCore`, avec une extension Top Shelf pour tvOS. La lecture repose sur KSPlayer (branche LGPL) ou VLCKit au choix, avec commentaires défilants. Le projet est adapté de dart_simple_live. Les plateformes sources ne sont pas détaillées dans le README.

## Comment c'est branché
```mermaid
flowchart TD
  A["AngelLiveDependencies"] --> B["AngelLiveCore"]
  B --> C["iOS/AngelLive"]
  B --> D["TV/AngelLiveTVOS"]
  B --> E["macOS/AngelLiveMacOS"]
  D --> F["TopShelfExtension"]
  G["AngelLiveUITests"] --> C
```

## Essayer
```bash
git clone https://github.com/pcccccc/AngelLive.git
cd AngelLive
```
Puis ouvrir `AngelLive.xcworkspace` dans Xcode.

## Coût et pièges
Xcode et iOS 17, macOS 15 ou tvOS 17. KSPlayer et VLCKit (`USE_VLC=1`) sont exclusifs à cause des symboles FFmpeg. La clé Bugsnag est facultative.

## Ce que ce n'est pas
Pas un serveur de diffusion ni un outil d'analyse de flux. Documentation en chinois, sponsorisée par un revendeur d'API.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : lecteur grand public pour plateformes Apple, sans composant réutilisable côté data.

