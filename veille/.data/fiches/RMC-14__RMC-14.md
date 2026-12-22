---
schema: 1
depot: RMC-14/RMC-14
source_readme_sha: ee5d4c5023028e1a
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# RMC-14/RMC-14

> **Jeu multijoueur asymétrique inspiré de Space Station 13, sur Robust Toolbox.**

## Le problème
Héberger ou créer du contenu pour ce serveur demande le moteur et le paquet de contenu ensemble.

## Ce que ça fait vraiment
Le code partagé alimente serveur et client en C#.
Prototypes, cartes et textures viennent de `Resources/`.
`RUN_THIS.py` initialise les sous-modules et télécharge le moteur.
Des tests unitaires et d'intégration vérifient le tout.

## Comment c'est branché
```mermaid
flowchart TD
  run["RUN_THIS.py"] --> eng["RobustToolbox"]
  eng --> sh["Content.Shared"]
  sh --> sv["Content.Server"]
  sh --> cl["Content.Client"]
  sv --> db["Content.Server.Database"]
  proto["Resources/Prototypes"] --> sh
```

## Essayer
Aucune commande shell dans le README : cloner, lancer `RUN_THIS.py`, puis compiler la solution.

## Coût et pièges
Besoin réel : une chaîne .NET pour compiler.
1 144 issues ouvertes.

## Ce que ce n'est pas
Pas un moteur générique : c'est le contenu d'un serveur précis.
Les joueurs passent par le lanceur SS14, pas par ce dépôt.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : développement de jeu en C#, hors de ton périmètre data et IA.

