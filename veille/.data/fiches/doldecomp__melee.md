---
schema: 1
depot: doldecomp/melee
source_readme_sha: 44bf44e4016c8373
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# doldecomp/melee

> **Décompilation** fidèle de Super Smash Bros Melee reconstruisant le binaire, pour moddeurs et rétro-ingénieurs.

## Le problème
Modifier ou étudier le jeu sans code source oblige à travailler sur le binaire.

## Ce que ça fait vraiment
Reconstruit `main.dol` à partir de sources C, à partir du DOL original que tu extrais de ton disque.
Le binaire peut être décalé : on ajoute ou retire du code.
Des outils Python aident à décompiler des fonctions et à comparer avec objdiff.

## Comment c'est branché
```mermaid
flowchart TD
  orig["orig/GALE01"] --> conf["configure.py"]
  cfg["config/GALE01"] --> conf
  conf --> melee["src/melee"]
  melee --> sysd["src/sysdolphin"]
  sysd --> dolphin["libs/dolphin"]
  melee --> msl["src/MSL"]
  chk["tools/check"] --> melee
```

## Essayer
```bash
git clone https://github.com/doldecomp/melee.git --depth=1
python configure.py
ninja
```

## Coût et pièges
Gratuit, sans licence déclarée. Il faut une copie du jeu (version US 1.02) et Dolphin.
Ninja requis, plus Wine ou Game Porting Toolkit hors Windows selon la plateforme.

## Ce que ce n'est pas
Pas un jeu jouable seul : aucun contenu n'est fourni.
Pas un portage PC.

## Alternatives
- encounter/objdiff : outil de comparaison à utiliser en complément, pas un substitut.

## Pour toi
À ignorer : passionnant en rétro-ingénierie, sans retombée data / IA.

