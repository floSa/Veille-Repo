---
schema: 1
depot: thomasdye12/TDS-Carplay
source_readme_sha: 4c925da693b64ac7
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, licence à clauses commerciales, mainteneur unique]
verdict: ignorer
---

# thomasdye12/TDS-Carplay

> **Application iOS** affichant vidéos et recopie d'écran sur un écran CarPlay, hors conduite.

## Le problème
CarPlay ne permet pas de regarder des vidéos ni de recopier librement l'écran du téléphone.

## Ce que ça fait vraiment
Lit des vidéos, propose un navigateur et recopie l'écran via ReplayKit.
Inclut réception AirPlay, serveur HTTP local et extension de partage.
Plusieurs fonctions visibles dans l'arborescence ne sont pas vérifiées par l'analyse du code.

## Comment c'est branché
```mermaid
flowchart TD
  M["MainView.swift"] --> S["TDSVideoMainScreen.swift"]
  S --> B["webview.swift"]
  S --> P["CustomVideoPlayerViewController.swift"]
  BR["SampleHandler.swift"] --> H["HTTPServer.swift"]
  H --> C["ScreenCaptureManager.swift"]
  A["TDSAirPlayReceiverManager.swift"] --> SC["CarPlaySceneDelegate.swift"]
```

## Essayer
Aucune commande documentée : télécharger le code, changer les bundle ID, compiler et lancer.

## Coût et pièges
Environnement de développement Apple nécessaire ; la bêta TestFlight est complète.
Usage personnel non commercial seulement ; ne pas utiliser en conduisant.

## Ce que ce n'est pas
Pas une application distribuée sur l'App Store ni un logiciel libre.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : divertissement embarqué à licence restrictive, sans lien avec la data ou l'IA.

