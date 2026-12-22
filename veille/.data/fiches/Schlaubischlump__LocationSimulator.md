---
schema: 1
depot: Schlaubischlump/LocationSimulator
source_readme_sha: e69ed56258949c96
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Schlaubischlump/LocationSimulator

> Application macOS qui simule la position d'appareils Apple, pour tester des applications géolocalisées.

## Le problème
Tester une application dépendante de la position impose de se déplacer réellement.

## Ce que ça fait vraiment
Elle fixe la position d'un appareil ou du simulateur iOS par un appui long sur une carte, sans jailbreak.
Elle simule des déplacements à pied, à vélo ou en voiture et la navigation vers un point.
Elle fonctionne par USB ou Wi-Fi.

## Comment c'est branché
```mermaid
flowchart TD
  ad["AppDelegate.swift"] --> app["Application.swift"]
  app --> vc["ViewController"]
  vc --> vw["Views"]
  vc --> ds["DeviceStatus.swift"]
  br["LocationSimulator-Bridging-Header.h"] --> ds
```

## Essayer
```bash
brew install --cask locationsimulator
```

## Coût et pièges
Gratuit ; il faut les fichiers DeveloperDiskImage de sa version iOS et le mode développeur à partir d'iOS 16.

## Ce que ce n'est pas
iOS 17 et les versions suivantes ne sont pas pris en charge par ce code.
Pas un outil de triche pour les jeux, usage que l'auteur ne soutient pas.

## Alternatives
- LocationSimulator de Watanabe Toshinori : l'inspiration d'origine, sans licence à l'époque.
- LocationSimulator2 : successeur en bêta, à code fermé.

## Pour toi
À ignorer : outil de test mobile limité aux anciennes versions d'iOS, sans lien avec la data.

