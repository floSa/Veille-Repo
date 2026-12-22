---
schema: 1
depot: ARM-software/CMSIS-DSP
source_readme_sha: 83d87fa26dd932ac
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# ARM-software/CMSIS-DSP

> Bibliothèque de calcul optimisée pour processeurs Cortex-M et Cortex-A, destinée aux développeurs embarqués.

## Le problème
Écrire à la main filtres, FFT ou calcul matriciel sur microcontrôleur donne un code lent et difficile à porter d'un cœur à l'autre. Les extensions vectorielles Helium et Neon demandent des noyaux spécifiques.

## Ce que ça fait vraiment
Elle fournit des noyaux d'algèbre, de filtrage, de transformées (FFT, MFCC, DCT), de statistiques et de ML classique (SVM, distances), en flottant et en virgule fixe. Une API C++ optionnelle (DSP++) fusionne les boucles. Un wrapper Python compatible NumPy permet de prototyper avant de porter en C. Une extension d'autodifférenciation est annoncée expérimentale.

## Comment c'est branché
```mermaid
flowchart TD
  INC["Include/dsp"] --> SRC["Source - noyaux"]
  PRIV["PrivateInclude"] --> SRC
  INC --> CPP["dsppp/Include"]
  INC --> PY["PythonWrapper/cmsisdsp_pkg"]
  TST["Testing/Source"] --> SRC
  PAT["Testing/Patterns"] --> TST
  EX["Examples/ARM"] --> INC
```

## Essayer
```bash
pip install cmsisdsp
```

## Coût et pièges
Gratuit. Il faut compiler avec `-O3 -ffast-math` ; `-fno-builtin` dégrade fortement les performances. Pour Neon, activer `-DARM_MATH_NEON` à la main. DSP++ n'est pas pris en charge avec Neon activé.

## Ce que ce n'est pas
Ni un framework de ML ni un moteur d'inférence de réseaux de neurones : l'autodiff vise le réglage fin embarqué et reste expérimentale. GCC donne de mauvaises performances en ciblant Helium.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu portes des features de signal (MFCC, filtres) sur microcontrôleur : le wrapper Python sert à valider le calcul avant le C.

