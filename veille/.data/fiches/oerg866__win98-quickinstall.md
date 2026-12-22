---
schema: 1
depot: oerg866/win98-quickinstall
source_readme_sha: e66565c2c0827827
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# oerg866/win98-quickinstall

> **Installateur sous Linux** qui déploie en quelques secondes des images préconfigurées de Windows 98 et ME.

## Le problème
Installer Windows 9x sur du matériel rétro ou moderne prend longtemps et demande patchs et pilotes à la main.
Beaucoup de machines ne savent pas démarrer en USB.

## Ce que ça fait vraiment
`sysprep` part d'une installation déjà fonctionnelle, retire la détection matérielle et la compresse au format MercyPak.
Un mini Linux écrit l'image d'un seul passage sur le disque, puis Windows redétecte le matériel avec une grosse bibliothèque de pilotes. Démarrage par CD, USB, disquette ou DOS.

## Comment c'est branché
```mermaid
flowchart TD
  SP["sysprep.py"] --> MP["mercypak.py"]
  MP --> ISO["makeiso.py"]
  BS["build.sh"] --> ISO
  ISO --> MAIN["installer/main.c"]
  MAIN --> DISK["install_disk.c"]
```

## Essayer
```bash
sudo dd if=win98qi_v0.9.6_ALL_usb.img of=/dev/sdc bs=1M status=progress
```

## Coût et pièges
Aucune licence déclarée, et il faut disposer de droits sur Windows.
`dd` et la touche F9 détruisent des données : vérifier le disque visé.

## Ce que ce n'est pas
Ce n'est pas un produit Microsoft ni un logiciel approuvé par Microsoft.
Construire ses propres images reste un travail complexe, et l'UEFI est très expérimental.

## Alternatives
Non documenté : le README ne cite que nLite pour comparer la méthode.

## Pour toi
À ignorer pour un profil data, car c'est un outil de rétro-informatique sans lien avec l'IA ; le format lu une seule fois en séquence est une astuce curieuse.

