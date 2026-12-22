---
schema: 1
depot: xemu-project/xemu
source_readme_sha: c33d35dfe26513b6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# xemu-project/xemu

> **Émulateur de la Xbox originale** dérivé de QEMU, pour joueurs et passionnés.

## Le problème
Faire tourner des jeux de la première Xbox sans la console.

## Ce que ça fait vraiment
D'après l'architecture, `hw/xbox` ajoute le matériel de la console au-dessus de `target/i386`.
L'affichage et les menus passent par `ui/console-gl.c` et `ui/xui`.
Le reste de l'arbre hérite de QEMU.

## Comment c'est branché
```mermaid
flowchart TD
  CPU["target/i386"] --> XB["hw/xbox"]
  XB --> PER["hw/misc et hw/net"]
  XB --> GL["ui/console-gl.c"]
  GL --> XUI["ui/xui"]
  TS["tests/qtest"] --> XB
```

## Essayer
Aucune commande documentée ; le README renvoie à xemu.app.

## Coût et pièges
Licence à vérifier ; 946 issues ouvertes. Les prérequis (fichiers système, jeux) ne sont pas documentés ici.

## Ce que ce n'est pas
Pas un émulateur des Xbox suivantes.
Le README ne contient qu'un lien.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : émulation de jeux, sans rapport avec ton métier.

