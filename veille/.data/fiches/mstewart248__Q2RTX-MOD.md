---
schema: 1
depot: mstewart248/Q2RTX-MOD
source_readme_sha: 9efce5197fd03dfc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# mstewart248/Q2RTX-MOD

> **Fork de Quake II RTX** qui ajoute DLSS et joue Quake, Quake III et Doom 3 en path tracing.

## Le problème
Q2RTX ne gère ni les DLSS récents ni le contenu du remaster 2023.

## Ce que ça fait vraiment
Ajoute Super Resolution, Ray Reconstruction, génération d'images et Reflex via NGX.
Offre quatre moteurs de rendu (Direct3D 12, Vulkan, logiciel, OpenGL).
Lit les données des remasters et de Quake III, avec bots, ombres, fumée et brouillard volumétrique.

## Comment c'est branché
```mermaid
flowchart TD
  cmake["CMakeLists.txt"] --> client["src/client"]
  client --> refresh["src/refresh rendu"]
  client --> game["src/baseq2 logique"]
  extern["extern dépendances"] --> refresh
  base["baseq2 matériaux"] --> refresh
  setup["setup installeur"] --> client
```

## Essayer
Aucune commande : télécharger `Q2RTX-Overdrive--win64.zip` depuis les releases, puis déposer ses fichiers `pak` dans `baseq2/`.

## Coût et pièges
Jeux originaux à posséder. DLL DLSS à fournir soi-même (310.9.16 ou plus récentes). Frame Generation demande une RTX 40, DLSS 5 une RTX 50.

## Ce que ce n'est pas
Ce n'est pas un produit NVIDIA officiel.
Les paks et les DLL NVIDIA ne sont pas inclus.

## Alternatives
- Quake II RTX : base officielle, sans les ajouts DLSS et remaster.
- Q2PRO : moteur modernisé sans path tracing.

## Pour toi
Ignorer pour le métier : intéressant seulement pour observer des intégrations DLSS et un débruitage par réseau de neurones.

