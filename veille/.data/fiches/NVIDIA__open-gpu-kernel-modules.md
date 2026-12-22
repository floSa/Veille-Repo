---
schema: 1
depot: NVIDIA/open-gpu-kernel-modules
source_readme_sha: 55db91bbb78b84cc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# NVIDIA/open-gpu-kernel-modules

> **Sources des modules noyau Linux** de NVIDIA, pour administrateurs de machines à GPU.

## Le problème
Des modules fermés compliquent le diagnostic et l'adaptation du pilote à un noyau particulier.

## Ce que ça fait vraiment
Publie la couche d'interface noyau (`kernel-open`) et le code indépendant de l'OS (`src`).
Produit les modules `nvidia`, `nvidia-drm`, `nvidia-modeset` et `nvidia-uvm`.
Un script extrait des firmwares pour le pilote Nouveau.
Fonctionne avec les GPU Turing et plus récents.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> OS["src/nvidia"]
  MK --> KO["kernel-open/nvidia"]
  OS --> KO
  COM["src/common"] --> UVM["kernel-open/nvidia-uvm"]
  MS["src/nvidia-modeset"] --> KM["kernel-open/nvidia-modeset"]
  NV["nouveau"] --> OS
```

## Essayer
```bash
make modules -j$(nproc)
make modules_install -j$(nproc)
```

## Coût et pièges
Les modules exigent le firmware GSP et l'espace utilisateur de la même version (615.78.08 ici). Désinstaller les anciens modules avant.

## Ce que ce n'est pas
Pas un pilote complet : CUDA et l'espace utilisateur restent propriétaires.
Le dépôt est un instantané par version, sans historique détaillé.

## Alternatives
Aucune alternative nommée dans le README, hormis Nouveau, cité comme intégration.

## Pour toi
À surveiller si tu administres tes serveurs GPU, car le code aide au diagnostic ; sinon les paquets de la distribution suffisent.

