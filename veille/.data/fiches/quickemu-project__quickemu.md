---
schema: 1
depot: quickemu-project/quickemu
source_readme_sha: b893c96143865bf7
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# quickemu-project/quickemu

> **Surcouche de QEMU** pour créer vite des machines virtuelles Linux, Windows ou macOS.

## Le problème
Configurer QEMU à la main demande de connaître des dizaines d'options.

## Ce que ça fait vraiment
`quickget` télécharge l'image d'un système et écrit la configuration.
`quickemu` détecte le matériel et lance la machine avec des réglages adaptés.
Partage de fichiers, SPICE, redirection de ports et SSH, passage USB, TPM pour Windows.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> QG["quickget"]
  QG --> IMG["Image de l'OS"]
  QG --> CFG["Fichier .conf"]
  U --> QE["quickemu"]
  CFG --> QE
  QE --> Q["QEMU"]
  Q --> VM["Machine virtuelle"]
```

## Essayer
```bash
quickget nixos unstable minimal
quickemu --vm nixos-unstable-minimal.conf
```

## Coût et pièges
Gratuit, MIT. Hôtes Linux et macOS ; les licences Windows et macOS restent à ta charge.

## Ce que ce n'est pas
Pas un hyperviseur : il s'appuie sur QEMU.
Pas un outil de conteneurs, ni de gestion de parc.

## Alternatives
Des interfaces tierces sont mentionnées dans la documentation, sans dépôt nommé hormis Quickgui.

## Pour toi
À surveiller, car c'est pratique pour tester un déploiement sur une distribution propre, là où un conteneur ne suffit pas.

