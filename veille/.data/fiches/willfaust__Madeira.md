---
schema: 1
depot: willfaust/Madeira
source_readme_sha: ce26da112acbf646
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# willfaust/Madeira

> **Exécute des jeux PC Windows sur iPhone sans jailbreak, pour curieux et joueurs.**

## Le problème
iOS n'exécute pas de logiciels Windows x86.

## Ce que ça fait vraiment
FEX-Emu traduit le code x86 en ARM64, Wine fournit Windows, DXMT et un D3D12 maison dessinent avec Metal.
Tout tourne dans un seul processus, le serveur Wine compris.
Bibliothèque de jeux, Steam et sauvegardes cloud, manettes et clavier.

## Comment c'est branché
```mermaid
flowchart TD
  APP["MadeiraApp.swift"] --> BR["FEXBridge.mm"]
  BR --> JIT["JITAllocator.c"]
  BR --> WINE["Wine ARM64EC"]
  WINE --> FEX["FEX"]
  WINE --> SRV["main_ios.c"]
  WINE --> DXMT["DXMT vers Metal"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/willfaust/Madeira.git
```

## Coût et pièges
iOS 26 minimum, JIT via débogueur et sideload avec un identifiant Apple (signature de 7 jours en gratuit).
Le runtime Visual C++ n'est pas fourni.

## Ce que ce n'est pas
Pas une app de l'App Store ni une compatibilité garantie : les performances varient fortement selon le jeu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À suivre comme prouesse de traduction binaire, sans usage pour la data ou l'IA.

