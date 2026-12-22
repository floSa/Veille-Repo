---
schema: 1
depot: linux-test-project/lcov
source_readme_sha: 2991f37c5a70cfe2
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# linux-test-project/lcov

> Suite en ligne de commande qui agrège des données de couverture en rapports HTML navigables.

## Le problème
Les sorties brutes de gcov et consorts sont illisibles sur un gros projet, et chaque langage a son format. On ne voit pas ce qui manque de tests.

## Ce que ça fait vraiment
Il capture la couverture C/C++ (y compris noyau Linux), convertit les données Python, Perl, LLVM, Cobertura et JaCoCo au format LCOV, puis génère un rapport HTML hiérarchique. Il calcule aussi une couverture différentielle avec regroupement par date et auteur. Des scripts de rappel gèrent Git et les critères de qualité.

## Comment c'est branché
```mermaid
flowchart TD
  PY["bin/py2lcov"] --> LCOV["bin/lcov"]
  LLVM["bin/llvm2lcov"] --> LCOV
  LCOV --> GENINFO["bin/geninfo"]
  LCOV --> LIB["lib/lcovutil.pm"]
  GEN["bin/genhtml"] --> LIB
  LIB --> XS["LcovUtil.xs"]
  GEN --> CRIT["scripts/criteria.pm"]
```

## Essayer
```bash
git clone https://github.com/linux-test-project/lcov.git
cd lcov
make PREFIX=$HOME/my_lcov install
lcov --directory path/to/my/testcase --capture --output-file app.info
genhtml -o html_report app.info
```

## Coût et pièges
Gratuit, GPL-2.0. Nécessite Perl avec de nombreux modules, sphinx-build pour la documentation et g++ 8 minimum pour l'extension XS. Si l'extension manque au chargement, le repli en Perl pur est silencieux et lent.

## Ce que ce n'est pas
Ce n'est pas un lanceur de tests ni un instrumenteur : la collecte vient de gcov, llvm-cov ou Coverage.py. La couverture n'existe qu'après exécution et sortie propre du programme.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile si un pipeline mêle extensions C++ et Python et que tu veux un rapport unique ; pour du Python seul, Coverage.py suffit.

