---
schema: 1
depot: nohajc/termux-adb
source_readme_sha: 818b67cad07947c4
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nohajc/termux-adb

> **adb et fastboot dans Termux** sans root, pour déboguer un Android depuis un autre.

## Le problème
Les paquets adb de Termux ne voient les appareils USB que sur un téléphone rooté.

## Ce que ça fait vraiment
Les binaires sont modifiés pour interroger `termux-usb`, qui fournit un descripteur après accord de l'utilisateur.
Un socket Unix transmet ce descripteur au processus parent.
Les commandes s'utilisent comme les originales et plusieurs appareils sont gérés.

## Comment c'est branché
```mermaid
flowchart TD
  INS["install.sh"] --> APT["dépôt apt termux-adb"]
  APT --> TADB["termux-adb"]
  APT --> TFB["termux-fastboot"]
  TADB --> TUSB["termux-usb"]
  TFB --> TUSB
```

## Essayer
```bash
curl -s https://raw.githubusercontent.com/nohajc/termux-adb/master/install.sh | bash
pkg upgrade
```

## Coût et pièges
Gratuit ; Termux et Termux:API viennent de F-Droid. Câble USB ou adaptateur OTG.
`termux-fastboot` est lent, et l'installation exécute un script distant dans un shell.

## Ce que ce n'est pas
Ce n'est pas la suite complète `android-tools`.
Ce n'est pas un moyen d'accéder à un appareil sans autorisation de débogage.

## Alternatives
- Le paquet `android-tools` de Termux : plus d'outils, mais root nécessaire.

## Pour toi
À ignorer sauf développement Android en mobilité, car rien ne touche à la data.

