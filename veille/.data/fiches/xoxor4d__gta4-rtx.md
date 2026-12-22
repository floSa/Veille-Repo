---
schema: 1
depot: xoxor4d/gta4-rtx
source_readme_sha: 0d79311c4c159121
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# xoxor4d/gta4-rtx

> **Mod de compatibilité RTX Remix** pour GTA IV, destiné aux joueurs équipés d'une carte récente.

## Le problème
Ce jeu ancien ne fonctionne pas tel quel avec le lancer de chemins de RTX Remix.

## Ce que ça fait vraiment
Il intercepte le rendu du jeu et envoie les maillages et les lumières à Remix.
Il ajoute DLSS, HDR, ciel volumétrique, menu F4 et un installateur.
Il embarque un runtime Remix et un fork de FusionFix.

## Comment c'est branché
```mermaid
flowchart TD
  GB["generate-buildfiles_vs22.bat"] --> PM["premake5.lua"]
  PM --> GT["src/gta4"]
  PM --> SI["src_installer"]
  GT --> SH["src/shared"]
  GT --> DP["deps"]
  SI --> AI["assets_installer"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/xoxor4d/gta4-rtx.git
```

## Coût et pièges
Il faut le jeu en version 1.2.0.59 et une carte NVIDIA puissante. Le processeur peut limiter les performances.
Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un remaster.
Tout ne fonctionne pas parfaitement, l'auteur le dit.

## Alternatives
Aucune nommée comme remplacement.

## Pour toi
À ignorer, car c'est un mod graphique de jeu sans apport pour la data.

