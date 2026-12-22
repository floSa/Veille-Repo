---
schema: 1
depot: devicekit/DeviceKit
source_readme_sha: ac45976f615d5cc2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# devicekit/DeviceKit

> **Remplacement de UIDevice** en Swift pour identifier les appareils Apple.

## Le problème
Les identifiants de modèle Apple sont bruts et changent à chaque nouvel appareil.

## Ce que ça fait vraiment
Type valeur donnant modèle, famille, simulateur, batterie, écran, capteurs et espace disque ; code généré à partir d'un gabarit gyb.

## Comment c'est branché
```mermaid
flowchart TD
  G["Device.swift.gyb"] --> Y["gyb.py"]
  Y --> D["Device.generated.swift"]
  D --> P["Package.swift"]
  D --> PS["DeviceKit.podspec"]
  P --> T["Tests.swift"]
```

## Essayer
```bash
git submodule add https://github.com/devicekit/DeviceKit.git
```

## Coût et pièges
iOS 11, tvOS 11 ou watchOS 4 minimum. La liste des modèles impose de mettre la bibliothèque à jour.

## Ce que ce n'est pas
Pas une bibliothèque Android, ni un outil de télémétrie.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : développement d'applications Apple uniquement.

