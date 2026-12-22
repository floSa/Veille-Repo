---
schema: 1
depot: NotProtonNot/NotProton
source_readme_sha: 337dc5c46da1a2cf
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers, compte à créer]
cout: payant
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# NotProtonNot/NotProton

> **Outil macOS** qui active Steam Play dans Steam pour lancer des jeux Windows via CrossOver.

## Le problème
Le client Steam de macOS ne propose pas la couche de compatibilité disponible sous Linux.

## Ce que ça fait vraiment
Force l'activation de Steam Play, présent mais inerte, et porte des composants de Proton.
Injecte une bibliothèque dans Steam et modifie une copie de CrossOver.
Gère les versions FEX et Rosetta, au choix par jeu.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/Sources Swift"] --> DY["dylib/hooks"]
  DY --> RES["dylib/resolver"]
  RES --> SIG["signatures/macos.arm64"]
  APP --> BR["setup-wine-tree.sh"]
  BR --> NP["ntdll-patch"]
  NP --> LS["lsteamclient"]
  SS["steam-shim"] --> LS
```

## Essayer
```bash
brew install --cask notprotonnot/notproton/notproton
```

## Coût et pièges
CrossOver (26.3 ou les préversions listées) est nécessaire, et il est payant. Ne pas utiliser avec Tuxera NTFS, risque de corruption.

## Ce que ce n'est pas
Ce n'est pas compatible avec Valve Anti-Cheat : pas de matchmaking.
Aucune alternative à CrossOver ne sera prise en charge. Le projet est très récent.

## Alternatives
- Kaon : but similaire, cité dans le README.
- mont127/Neutron : idée proche, mise en œuvre différente.

## Pour toi
À ignorer, car c'est du jeu sur Mac, sans aucun usage data ou IA.

