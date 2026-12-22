---
schema: 1
depot: nab138/iloader
source_readme_sha: a01208f360387436
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# nab138/iloader

> **Application de bureau** qui installe SideStore ou des fichiers IPA sur un appareil iOS.

## Le problème
Installer des applications hors boutique et gérer les fichiers de jumelage est laborieux.

## Ce que ça fait vraiment
Application Tauri : l'interface React appelle des commandes Rust pour le compte Apple, l'appareil via usbmuxd, le jumelage et la signature.
Gère certificats et identifiants d'applications.

## Comment c'est branché
```mermaid
flowchart TD
  APP["src/App.tsx"] --> ID["AppleID.tsx"]
  APP --> DEV["Device.tsx"]
  ID --> ACC["account.rs"]
  DEV --> DRS["device.rs"]
  ACC --> LIB["lib.rs"]
  DRS --> LIB
  PAIR["pairing.rs"] --> DRS
```

## Essayer
```bash
bun i
bun tauri dev
bun tauri build
```

## Coût et pièges
On se connecte avec son identifiant Apple : préférer un compte secondaire. Télécharger uniquement depuis les sources officielles. 518 issues ouvertes.

## Ce que ce n'est pas
Pas un outil Apple ; une refonte est annoncée.

## Alternatives
Aucune présentée comme alternative dans le README.

## Pour toi
Sans rapport avec la data, à ignorer sauf besoin personnel sur iPhone.

