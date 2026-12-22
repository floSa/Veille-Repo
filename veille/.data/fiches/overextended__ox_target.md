---
schema: 1
depot: overextended/ox_target
source_readme_sha: e8f8f5c2209fdb3d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# overextended/ox_target

> **Système d'interaction par ciblage pour serveurs de jeu FiveM et RedM.**

## Le problème
Les joueurs d'un serveur doivent pouvoir interagir avec entités et zones, sans que les scripts s'écrasent entre eux.

## Ce que ça fait vraiment
Ciblage du monde, des entités et des zones, avec menus imbriqués.
Vérifie groupes et objets selon le framework.
Compatibilité partielle avec qtarget.

## Comment c'est branché
```mermaid
flowchart TD
  F["fxmanifest.lua"] --> M["client/main.lua"]
  M --> A["client/api.lua"]
  M --> S["client/state.lua"]
  Q["compat/qtarget.lua"] --> A
  M --> W["web/js/main.js"]
  W --> O["createOptions.js"]
```

## Essayer
Aucune commande documentée : télécharger `ox_target.zip` depuis la dernière release.

## Coût et pièges
Gratuit (MIT). Exige un serveur FiveM ou RedM.

## Ce que ce n'est pas
Pas un jeu ni un framework complet de serveur.
La compatibilité qtarget n'est que partielle.

## Alternatives
- qtarget : le prédécesseur, dont la compatibilité est partielle.

## Pour toi
Ignorer : ressource de serveur de jeu, sans lien avec ton métier.

