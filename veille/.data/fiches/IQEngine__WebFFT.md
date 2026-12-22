---
schema: 1
depot: IQEngine/WebFFT
source_readme_sha: 0c7d0ffcfa0ea4f7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [archivé]
verdict: ignorer
---

# IQEngine/WebFFT

> **Méta-bibliothèque FFT** pour le web, qui choisit l'implémentation JavaScript ou WebAssembly la plus rapide.

## Le problème
La performance d'une FFT varie selon le navigateur et la machine, et aucune bibliothèque ne gagne partout.

## Ce que ça fait vraiment
Regroupe plusieurs sous-bibliothèques derrière une interface unique.
`profile()` les chronomètre et retient la meilleure pour les appels suivants.
Gère les FFT complexes, réelles (`fftr`) et 2D ; la taille doit être une puissance de deux.

## Comment c'est branché
```mermaid
flowchart TD
  idx["lib/index.js"] --> cap["checkCapabilities.js"]
  idx --> kiss["kissfft/webfftWrapper.js"]
  idx --> wasm["wasmfft/wasmfftWrapper.js"]
  idx --> srt["sortPerformance.js"]
  app["site/src/App.tsx"] --> ww["webworker.tsx"]
  ww --> idx
```

## Essayer
```bash
npm run test
```
En code : `import webfft from "webfft"`, puis `new webfft(1024)` et `fft.profile()`.

## Coût et pièges
Gratuit, MIT. Appeler `dispose()` pour libérer la mémoire Wasm. Dépôt archivé.

## Ce que ce n'est pas
Ce n'est plus maintenu.
Le slogan de vitesse du README n'est pas un benchmark indépendant.

## Alternatives
Aucune alternative nommée dans le README hormis les sous-bibliothèques intégrées.

## Pour toi
Ignorer : archivé ; l'idée de profiler plusieurs implémentations au démarrage est le seul point à retenir.

