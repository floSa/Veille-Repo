---
schema: 1
depot: timschneeb/GalaxyBudsClient
source_readme_sha: a71fe613ec50a135
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# timschneeb/GalaxyBudsClient

> **Gestionnaire non officiel** des écouteurs Samsung Galaxy Buds sur ordinateur.

## Le problème
L'application officielle vise Android et ne montre pas tout ce que les écouteurs savent faire.

## Ce que ça fait vraiment
Configure les écouteurs : batterie détaillée, diagnostics, actions tactiles, flash de firmware sur certains modèles.
Dialogue en RFCOMM avec un protocole rétro-conçu ; une implémentation Bluetooth par système.

## Comment c'est branché
```mermaid
flowchart TD
  ui["GalaxyBudsClient/Interface"] --> msg["GalaxyBudsClient/Message"]
  msg --> plat["Platform/Interfaces"]
  plat --> win["Platform.Windows"]
  plat --> lin["Platform.Linux"]
  plat --> osx["Platform.OSX"]
  gen["GalaxyBudsClient.Generators"] --> msg
```

## Essayer
```bash
flatpak install me.timschneeberger.GalaxyBudsClient
yay -S galaxybudsclient-bin
winget install timschneeb.GalaxyBudsClient
```

## Coût et pièges
Gratuit sur ordinateur ; la version Android est payante. Le Flatpak est isolé et ne démarre pas seul automatiquement.

## Ce que ce n'est pas
Non affilié à Samsung. Flasher un firmware comporte un risque pour les écouteurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utilitaire de matériel audio, intéressant seulement si tu possèdes ces écouteurs.

