---
schema: 1
depot: samhenrigold/LightTouchMac
source_readme_sha: e4e7bc3aa0a2a01b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# samhenrigold/LightTouchMac

> **Émulateur Mac d'anciens iPhone, iPod touch et iPad avec leur firmware d'origine.**

## Le problème
Les anciens appareils Apple et leurs apps d'époque deviennent impossibles à faire tourner.

## Ce que ça fait vraiment
Fait démarrer le firmware Apple dans un émulateur : écran d'accueil, apps, Wi-Fi, photos.
Simule le réseau cellulaire sur les iPhone.
Inclut un iPod touch prêt à l'emploi et télécharge les autres firmwares en vérifiant leur empreinte.
La plupart des versions sont marquées expérimentales.

## Comment c'est branché
```mermaid
flowchart TD
  UI["LightTouchMac/UI"] --> FE["Features"]
  FE --> LIB["Library"]
  LIB --> CORE["LightTouchCore"]
  CORE --> FW["FirmwareKit"]
  CORE --> HR["HostRuntime"]
  HR --> DR["DeviceRuntime"]
  LIB --> SRV["LightTouchServices"]
```

## Essayer
```bash
xcodebuild test -project LightTouchMac.xcodeproj -scheme LightTouchMac -testPlan Unit
```
Pour l'usage courant : télécharger `Light Touch.app` depuis les Releases.

## Coût et pièges
macOS 14.4 ou plus ; le firmware vient d'Apple ou d'archives publiques.
Licence GPL-2.0 ; projet écrit avec des outils de code agentique.

## Ce que ce n'est pas
Pas de version Windows, Linux ou web, et aucun appareil plus récent que la liste : ces demandes sont fermées.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : curiosité de rétro-informatique, sans lien avec tes projets data ou IA.

