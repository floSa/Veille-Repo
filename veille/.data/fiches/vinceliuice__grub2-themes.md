---
schema: 1
depot: vinceliuice/grub2-themes
source_readme_sha: b38dd0b8fec39ac8
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# vinceliuice/grub2-themes

> **Thèmes graphiques pour le chargeur GRUB**, destinés aux utilisateurs de Linux.

## Le problème
L'écran de démarrage de GRUB est austère et pénible à habiller à la main selon la résolution.

## Ce que ça fait vraiment
`install.sh`, ou le module du `flake.nix`, choisit la configuration adaptée à la résolution.
Copie polices PF2 et fonds dans le dossier des thèmes.
Quatre thèmes (tela, vimix, stylish, whitesur), résolutions de 1080p à 4k et résolution personnalisée.

## Comment c'est branché
```mermaid
flowchart TD
  NIX["flake.nix"] --> SH["install.sh"]
  SH --> T1["theme-1080p.txt"]
  SH --> T2["theme-2k.txt"]
  SH --> T4["theme-4k.txt"]
  MK["makefont.sh"] --> FONT["dejavu_sans_16.pf2"]
  SH --> FONT
```

## Essayer
```sh
sudo ./install.sh -t tela -s 2k
sudo ./install.sh -r -t tela
```

## Coût et pièges
Exécuté en root et touche au démarrage : vérifier avant. ImageMagick est requis pour un fond personnalisé.
Sur NixOS, il faut activer les flakes, encore signalés comme instables.

## Ce que ce n'est pas
Pas un chargeur de démarrage : seulement son apparence.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pure décoration, sans aucun usage data ou IA.

