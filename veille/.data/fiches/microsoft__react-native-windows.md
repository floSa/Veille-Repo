---
schema: 1
depot: microsoft/react-native-windows
source_readme_sha: 9d4c17ea74171637
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# microsoft/react-native-windows

> **Support Windows pour React Native**, destiné aux développeurs d'applications JavaScript sur PC et Xbox.

## Le problème
React Native ne cible pas nativement Windows sans extension.

## Ce que ça fait vraiment
Un cœur natif C++ (`vnext`) rend les applications React sur les appareils du SDK Windows 10.
Des paquets JavaScript le pilotent, avec une application de test de bout en bout.
La nouvelle architecture Fabric cible la composition native et WinAppSDK.

## Comment c'est branché
```mermaid
flowchart TD
  RNW["packages/@react-native-windows"] --> MRN["vnext/Microsoft.ReactNative"]
  SH["vnext/Shared"] --> MRN
  MSO["vnext/Mso"] --> MRN
  EXT["vnext/external"] --> MRN
  E2E["packages/e2e-test-app-fabric"] --> MRN
  ADO[".ado/ci-pipeline.yml"] --> E2E
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au guide de démarrage.

## Coût et pièges
Gratuit. Appareils Windows 10 SDK requis et chaîne de développement Windows à installer.

## Ce que ce n'est pas
Pas React Native complet : c'est l'extension Windows.
Pas pour macOS, traité à part.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car les applications de bureau en React sont loin de la data et du MLOps.

