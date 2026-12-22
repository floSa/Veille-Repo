---
schema: 1
depot: Swordfish90/cool-retro-term
source_readme_sha: 0a155d07beb90d57
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# Swordfish90/cool-retro-term

> **Émulateur de terminal** imitant les écrans cathodiques, pour Linux et macOS.

## Le problème
Un terminal ordinaire n'a pas le charme des vieux écrans ; ici le besoin est esthétique.

## Ce que ça fait vraiment
Affiche un terminal basé sur qmltermwidget avec effets d'écran cathodique.
Les shaders sont précompilés selon les effets activés.
Couleurs, polices et effets se règlent par le menu contextuel.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.cpp"] --> Q["main.qml"]
  Q --> T["TerminalWindow.qml"]
  T --> S["ShaderTerminal.qml"]
  S --> F["terminal_dynamic.frag"]
  T --> B["BurnInEffect.qml"]
  Q --> P["SettingsWindow.qml"]
```

## Essayer
Aucune commande documentée : AppImage, dmg ou paquet de la distribution.

## Coût et pièges
Qt6 requis. Aucune licence détectée par le catalogue ; vérifier avant réutilisation du code.

## Ce que ce n'est pas
Pas pour Windows, et pas un terminal pensé pour la productivité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : agrément visuel sans effet sur ton travail.

