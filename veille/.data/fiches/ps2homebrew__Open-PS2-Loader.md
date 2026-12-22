---
schema: 1
depot: ps2homebrew/Open-PS2-Loader
source_readme_sha: aa2125d760c72a0a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ps2homebrew/Open-PS2-Loader

> **Chargeur de jeux et d'applications** pour PS2 et PS3 rétrocompatibles, depuis des supports externes.

## Le problème
Le lecteur optique des PS2 vieillit et les disques s'abîment.
Il faut pouvoir lancer ses jeux depuis une clé USB, un partage réseau ou un disque dur.

## Ce que ça fait vraiment
Charge des jeux ISO ou ZSO depuis USB, carte SD (MX4SIO), iLink, SMBv1 ou disque dur.
Gère cartes mémoire virtuelles, codes de triche PS2RD, thèmes et émulation de manette selon la variante.
Un serveur NBD expose le disque de la console au PC.
`ziso.py` compresse les images au format ZSO.

## Comment c'est branché
```mermaid
flowchart TD
  opl["src/opl.c"] --> gui["src/gui.c"]
  opl --> sup["src/bdmsupport.c"]
  sup --> core["ee_core/src/main.c"]
  core --> sys["ee_core/src/syshook.c"]
  core --> cdvd["modules/iopcore/cdvdman"]
  cdvd --> smb["modules/network/smbinit"]
  core --> mc["modules/mcemu"]
```

## Essayer
```bash
pip install lz4
python ziso.py -c 2 "input.iso" "output.zso"
nbd-client -l 192.168.1.45
```

## Coût et pièges
Une PS2, ou une PS3 rétrocompatible (cartes COK-001 et COK-002), et un point d'entrée pour lancer OPL.
Les jeux fragmentés peuvent figer l'écran ; en FAT32, plus de 4 Go impose le format USBExtreme. Licence AFL-3.0.

## Ce que ce n'est pas
Pas un émulateur : il tourne sur la console elle-même.
SMB est limité à la version 1 du protocole, et le serveur NBD de la version stable a des bogues signalés.

## Alternatives
- RiptOPL : fork qui s'appuie fortement sur des outils LLM pour accélérer le développement.

## Pour toi
Ignorer pour un profil data / IA / MLOps : c'est du homebrew console, sans lien avec ton métier.

