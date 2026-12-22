---
schema: 1
depot: react/react-native
source_readme_sha: cd1286873f407918
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# react/react-native

> **Framework d'applications natives** Android et iOS écrites en React et JavaScript.

## Le problème
Développer séparément pour iOS et Android double le travail et demande deux compétences natives.

## Ce que ça fait vraiment
Les composants React sont rendus par des vues natives de chaque plateforme.
Des modules natifs exposent le code de la plateforme au JavaScript, et Fast Refresh applique les changements sans recompiler.
Le README recommande de passer par un framework, Expo en tête.

## Comment c'est branché
```mermaid
flowchart TD
  app["React app"] --> api["React Native APIs"]
  api --> ui["BridgelessUIManager.js"]
  ui --> fabric["UIManagerBinding.cpp"]
  fabric --> views["RCTViewManager.h"]
  views --> platform["Platform UI"]
  server["runDevServer.js"] --> app
```

## Essayer
```bash
npx create-expo-app@latest
```

## Coût et pièges
Gratuit sous MIT. La compilation native suppose les outils Android et iOS, que le README ne détaille pas.

## Ce que ce n'est pas
Pas un site web emballé dans une fenêtre : le rendu est natif. Ce n'est pas non plus une solution pour applications Python.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Pertinent seulement si tu dois livrer une application mobile autour d'un modèle et connais déjà React ; sinon hors de ton champ.

