---
schema: 1
depot: sdli1995/dlssg_for_sm86
source_readme_sha: 1a52fdbe59a8d58d
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# sdli1995/dlssg_for_sm86

> **DLL proxy** qui active la génération d'images DLSS-G sur les cartes RTX 20 et 30.

## Le problème
NVIDIA réserve la génération d'images aux cartes récentes. Les possesseurs de RTX 20 et 30 n'y ont pas accès.

## Ce que ça fait vraiment
Une DLL `version.dll` placée à côté du jeu charge un backend, le runtime NVIDIA et des noyaux CUDA recompilés.
Elle fait passer la carte pour une architecture plus récente auprès du jeu.
Propose DLSS-G jusqu'à 6X, un moteur XeSS-FG optionnel et une super-résolution INT8.
Le README publie des temps GPU mesurés par carte et résolution.

## Comment c'est branché
```mermaid
flowchart TD
  VD["version.dll proxy"] --> INI["dlssg_sm86.ini"]
  VD --> BK["sm86_backend.dll"]
  BK --> RT["nvngx_dlssg.dll"]
  BK --> KN["fg_kernels.dll"]
  BK --> XE["xefg_kernels.dll"]
  ALT["alternatives dxgi.dll"] --> BK
```

## Essayer
Aucune commande documentée : copier `version.dll`, `dlssg_sm86.ini` et le dossier `dlssg_sm86\` près de l'exécutable du jeu, puis activer la génération d'images.

## Coût et pièges
Windows x64, D3D12, carte RTX 20 ou 30 et pilote R580 ou plus. Distribution binaire avec certificat auto-signé. Le README annonce du GPLv3 pour ses sources, mais le catalogue ne trouve aucune licence, et le paquet embarque des composants NVIDIA.

## Ce que ce n'est pas
Ce n'est pas un projet de NVIDIA ni un code auditable ici. Les gains hors ligne ne sont pas des gains d'images par seconde en jeu. Une modification de DLL dans un jeu peut poser problème avec les protections en ligne.

## Alternatives
Aucune alternative nommée de façon exploitable dans le README.

## Pour toi
À ignorer : binaires non auditables injectés dans des jeux, à droits incertains ; seul l'écrit sur les noyaux INT8 à coeurs tensoriels a un intérêt de curiosité.

