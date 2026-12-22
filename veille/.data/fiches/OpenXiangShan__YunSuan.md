---
schema: 1
depot: OpenXiangShan/YunSuan
source_readme_sha: 8b5c9dc564127808
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# OpenXiangShan/YunSuan

> **Unités fonctionnelles arithmétiques** en Chisel du processeur XiangShan, pour les concepteurs de matériel.

## Le problème
Des unités de calcul d'un processeur doivent être vérifiées sur un grand nombre d'opérations.
Les tester sans banc dédié est lent et peu fiable.

## Ce que ça fait vraiment
Regroupe les unités fonctionnelles de XiangShan.
make emu compile un émulateur de test avec Mill et Verilator.
emu_parallel.py lance plusieurs émulations en parallèle, puis log_analyse.py résume les erreurs.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> BSC["build.sc et build.sbt"]
  BSC --> SM["src/main unites Chisel"]
  SM --> ST["src/test emulateur"]
  ST --> EP["scripts/emu_parallel.py"]
  EP --> LOG["log/"]
  LOG --> LA["scripts/log_analyse.py"]
```

## Essayer
```bash
make emu
./build/emu
cd scripts
python3 emu_parallel.py 10 100
python3 log_analyse.py
```

## Coût et pièges
Verilator et Mill à installer. Licence MulanPSL-2.0.

## Ce que ce n'est pas
Ce n'est pas un processeur complet, seulement des unités de calcul.
Ce n'est pas une bibliothèque logicielle de calcul numérique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est de la conception de circuits, sans usage en apprentissage automatique côté logiciel.

