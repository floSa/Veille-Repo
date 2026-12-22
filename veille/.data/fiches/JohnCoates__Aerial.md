---
schema: 1
depot: JohnCoates/Aerial
source_readme_sha: 2b555c397da3cce0
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# JohnCoates/Aerial

> **Ancien dépôt** de l'économiseur d'écran macOS Aerial, aux vues aériennes d'Apple TV.

## Le problème
Les vidéos aériennes de l'Apple TV n'étaient pas disponibles comme économiseur d'écran sur Mac. Ce dépôt les a apportées au format `.saver`.

## Ce que ça fait vraiment
Économiseur d'écran en Swift avec une petite application hôte et un panneau de préférences. Les traductions viennent de `Resources/Community`, les mises à jour de `appcast.xml`. La version 4.0 a été réécrite en App Extension, désormais développée dans un autre dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  XP["Aerial.xcodeproj"] --> AS["Aerial/Source"]
  XP --> AA["Aerial/App/AppDelegate.swift"]
  MU["Resources/MainUI"] --> AS
  CO["Resources/Community"] --> MU
  AA --> MU
  AC["appcast.xml"] --> AA
  TE["Tests/PreferencesTests.swift"] --> AS
```

## Essayer
Aucune commande documentée. Le README renvoie au site aerialscreensaver.github.io et au nouveau dépôt.

## Coût et pièges
Gratuit, sous MIT. macOS uniquement. Installer depuis ce dépôt revient à prendre l'ancienne version.

## Ce que ce n'est pas
Ce n'est plus le dépôt de développement actif : il est présenté comme historique. Ce n'est pas non plus la version 4.0 en App Extension.

## Alternatives
- AerialScreensaver/Aerial : le dépôt actuel de l'application, à préférer.

## Pour toi
À ignorer, car c'est une archive d'un outil de confort macOS, sans lien avec la data ou le MLOps.

