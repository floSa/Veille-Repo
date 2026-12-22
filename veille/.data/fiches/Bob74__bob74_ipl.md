---
schema: 1
depot: Bob74/bob74_ipl
source_readme_sha: 9b4c1c0df6f0550e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Bob74/bob74_ipl

> **Ressource FiveM** qui comble les trous de la carte de GTA V et personnalise les intérieurs.

## Le problème
Certaines zones de la carte ne sont pas chargées par défaut sur un serveur multijoueur.

## Ce que ça fait vraiment
Charge les IPL manquants et expose des fonctions pour modifier les intérieurs depuis d'autres ressources.
`client.lua` charge les modules par DLC.
Des observateurs gèrent le masquage des bureaux et manoirs ; les fichiers sont dans `stream/`.

## Comment c'est branché
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> CL["client.lua"]
  CL --> CM["lib/common.lua"]
  CL --> GT["gtav/"]
  CL --> GO["gta_online/"]
  FX --> ST["stream/"]
  OB["officeCullHandler.lua"] --> DL["dlc_finance"]
```

## Essayer
```bash
# copier bob74_ipl dans resources, puis dans server.cfg :
start bob74_ipl
```

## Coût et pièges
Serveur FiveM et GTA V requis. Les valeurs par défaut se consultent dans le wiki.

## Ce que ce n'est pas
Pas un mode de jeu ni une carte nouvelle.

## Alternatives
Aucune nommée dans le README ; le script s'appuie sur celui de Mikeeh.

## Pour toi
Ignorer : ressource de serveur de jeu, sans rapport avec la data ou le MLOps.

