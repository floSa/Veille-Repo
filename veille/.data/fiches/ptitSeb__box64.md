---
schema: 1
depot: ptitSeb/box64
source_readme_sha: fdf56025a96f254d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# ptitSeb/box64

> **Émulateur utilisateur x86_64** pour exécuter des programmes Linux sur Arm, RISC-V ou LoongArch.

## Le problème
De nombreux logiciels et jeux n'existent qu'en x86_64 et ne tournent pas sur une machine Arm ou RISC-V.

## Ce que ça fait vraiment
Interprète le code x86_64 et le recompile à la volée (DynaRec), annoncé 5 à 10 fois plus rapide que l'interpréteur seul. Redirige les appels système vers les bibliothèques natives. Met en cache le code généré (jusqu'à 2 Go) et gère Wine et Proton.

## Comment c'est branché
```mermaid
flowchart TD
  conf["system/box64.box64rc"] --> ctx["src/box64context.c"]
  ctx --> emu["src/emu"]
  emu --> dyn["src/dynarec"]
  emu --> wrap["src/wrapped"]
  emu --> wrap32["src/wrapped32"]
  gen["wrapperhelper"] --> wrap
```

## Essayer
```bash
box64 ./program [args]
box64-bash
box64 -k
```

## Coût et pièges
Gratuit. Hôte 64 bits petit-boutiste avec bibliothèques 64 bits ; Box86 ou Box32 (encore expérimental) pour le 32 bits.

## Ce que ce n'est pas
Pas une machine virtuelle : Linux seulement, en espace utilisateur. La compatibilité varie selon les jeux et l'OpenGL disponible.

## Alternatives
- Box86 : pour les binaires 32 bits.

## Pour toi
À surveiller si tu déploies sur ARM (edge, Raspberry Pi) et qu'une dépendance n'existe qu'en x86_64 ; sinon inutile.

