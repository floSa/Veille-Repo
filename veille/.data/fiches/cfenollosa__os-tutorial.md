---
schema: 1
depot: cfenollosa/os-tutorial
source_readme_sha: f751e156692e9873
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# cfenollosa/os-tutorial

> **Tutoriel** abandonné qui construit un système d'exploitation pas à pas, du boot au noyau C.

## Le problème
Lire un noyau existant ne suffit pas à comprendre le démarrage d'un système.

## Ce que ça fait vraiment
Des dossiers numérotés reprennent le code précédent et ajoutent une étape.
Secteur de boot en assembleur, passage en 32 bits, noyau C, écran, interruptions, clavier, mini libc, shell, malloc.
Leçons courtes, peu de théorie, code commenté.

## Comment c'est branché
```mermaid
flowchart TD
  A["01 bootsector"] --> B["09 32bit-gdt"]
  B --> C["10 32bit-enter"]
  C --> D["13 kernel.c"]
  D --> E["16 screen.c"]
  E --> F["18 idt.c"]
  F --> G["22 mem.c"]
```

## Essayer
Aucune commande documentée dans le README : on suit les dossiers dans l'ordre.

## Coût et pièges
Gratuit, BSD-3-Clause. Aisance avec la programmation bas niveau requise.

## Ce que ce n'est pas
L'auteur le déclare ancien et abandonné, avec des défauts techniques et de conception.
Pas de gestion mémoire avancée ni de système de fichiers.

## Alternatives
- OSDev wiki : source de référence citée par l'auteur.

## Pour toi
Curiosité système sans retombée data ; prendre une source plus récente si le sujet t'intéresse.

