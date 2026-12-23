---
schema: 1
depot: amoghmunikote/cmpunlocker
source_readme_sha: 3998794501cd3ba2
ecrite_le: 2026-12-23
nature: outil
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# amoghmunikote/cmpunlocker

> **Script Linux** qui débride la carte NVIDIA CMP 170HX, pour qui recycle du matériel de minage.

## Le problème
La CMP 170HX, carte de minage, est bridée par sa configuration firmware et OTP.
Sa mémoire et son débit de calcul disponibles sont très inférieurs à ce que le matériel permet.

## Ce que ça fait vraiment
`install.sh` télécharge les sources de `open-gpu-kernel-modules`, applique des correctifs et compile le module.
Le README annonce 64 Go sur les cartes 8 Go et 40 Go sur les cartes 10 Go, le calcul SM complet, PCIe Gen 2, l'ECC et le passthrough VFIO.
Un service systemd relance l'entraînement du lien PCIe. `remove.sh` désinstalle.

## Comment c'est branché
```mermaid
flowchart TD
  IN["install.sh"] --> LB["common/lib.sh"]
  LB --> CS["common/constants.yaml"]
  IN --> BU["driver/build.sh"]
  BU --> PA["driver/patches"]
  IN --> SV["systemd/gen2.service"]
  SV --> RT["tools/retrain.sh"]
  VE["verify.sh"] --> BU
```

## Essayer
```bash
sudo ./install.sh
sudo ./install.sh --profile=8gb
sudo ./remove.sh --yes
```
Redémarrer après installation ou désinstallation.

## Coût et pièges
Exige une CMP 170HX, Linux x86-64, root, nvidia-open 610 ou plus récent, les en-têtes du noyau et Python 3 à la compilation.
Secure Boot doit être désactivé (modules non signés). Accès réseau requis à la première installation.

## Ce que ce n'est pas
Pas un déblocage générique de GPU : une seule carte est visée.
Ni pris en charge ni garanti par NVIDIA ; une mise à jour du pilote ou du noyau peut obliger à recompiler.
La stabilité sur la durée des 64 Go n'est pas documentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : beaucoup de VRAM à bas prix intéresse les LLM locaux, mais le montage est non officiel et demande à être éprouvé avant tout achat.

