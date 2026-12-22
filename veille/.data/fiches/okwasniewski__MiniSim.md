---
schema: 1
depot: okwasniewski/MiniSim
source_readme_sha: 419898121da68cbc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# okwasniewski/MiniSim

> Petite application de barre de menus macOS qui lance émulateurs Android et simulateurs iOS.

## Le problème
Démarrer un émulateur oblige à ouvrir un IDE lourd ou à retenir des commandes.

## Ce que ça fait vraiment
Elle liste les appareils via xcrun et l'émulateur du SDK Android, puis les lance d'un raccourci.
Elle démarre à froid, coupe l'audio, copie nom, UDID ou identifiant ADB et supprime des simulateurs.
Elle accepte des drapeaux de lancement par défaut et des commandes personnalisées.

## Comment c'est branché
```mermaid
flowchart TD
  menu["Menu.swift"] --> list["DeviceListSection.swift"]
  list --> disc["DeviceDiscoveryService.swift"]
  list --> act["ActionExecutor.swift"]
  act --> sh["Shell.swift"]
  as["LaunchDeviceCommand.swift"] --> act
  custom["CustomCommandService.swift"] --> act
```

## Essayer
```bash
brew install --cask minisim
```

## Coût et pièges
Gratuit ; il faut Xcode et Android Studio correctement configurés.

## Ce que ce n'est pas
Pas un émulateur : elle pilote ceux déjà installés.
Ne fonctionne pas hors de macOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil de confort pour développeurs mobiles, sans usage en data ou IA.

