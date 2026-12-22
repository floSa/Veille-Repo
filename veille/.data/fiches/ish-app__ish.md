---
schema: 1
depot: ish-app/ish
source_readme_sha: 7d8cf2ee9820f05f
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# ish-app/ish

> **Shell Linux sur iOS** par émulation x86 en mode utilisateur, pour utilisateurs d'iPhone et d'iPad.

## Le problème
iOS n'offre pas de terminal Linux. iSH en simule un sans déverrouiller l'appareil.

## Ce que ça fait vraiment
Émule un processeur x86 avec un interpréteur à gadgets écrits en assembleur, traduit les appels système et simule un système de fichiers pour une distribution Alpine. Une version en ligne de commande permet de tester hors iOS.

## Comment c'est branché
```mermaid
flowchart TD
  T["app/Terminal.m"] --> TTY["fs/tty.c"]
  R["app/Roots.m"] --> F["fs/fake.c"]
  C["kernel/calls.c"] --> A["asbestos/asbestos.c"]
  A --> G["gadgets-aarch64/entry.S"]
  C --> M["kernel/memory.c"]
  C --> F
```

## Essayer
```bash
meson build
cd build
ninja
./ish -f alpine /bin/sh
```

## Coût et pièges
L'application existe sur l'App Store et TestFlight. Compiler demande Python 3, Meson, Ninja, Clang, LLD, sqlite3 et libarchive, plus Xcode pour iOS. Le système Alpine se prépare avec `tools/fakefsify`.

## Ce que ce n'est pas
Pas une machine virtuelle ni du Linux natif : l'émulation est lente par nature. L'auteur prévient que le code assembleur est difficile à maintenir.

## Alternatives
Non documenté.

## Pour toi
À ignorer pour la data et l'IA, car l'émulation x86 sur téléphone ne supporte aucune charge sérieuse.

