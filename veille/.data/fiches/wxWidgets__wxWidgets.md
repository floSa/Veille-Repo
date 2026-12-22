---
schema: 1
depot: wxWidgets/wxWidgets
source_readme_sha: 5ab929039d3c8d39
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# wxWidgets/wxWidgets

> **Un framework C++ d'interfaces graphiques** à contrôles natifs, pour applications de bureau multiplateformes.

## Le problème
Maintenir une interface native distincte pour Windows, macOS et Linux triple le travail.
Les différences hors interface s'ajoutent.

## Ce que ça fait vraiment
Expose une API unique dans `include/wx`, implémentée par un socle commun puis par plateforme (msw, gtk, osx).
Cible Windows, les Unix avec GTK+ et macOS, avec tout compilateur C++11.
Livre plus d'une centaine d'exemples et une documentation étendue.

## Comment c'est branché
```mermaid
flowchart TD
  inc["include/wx"] --> com["src/common"]
  com --> msw["src/msw"]
  com --> gtk["src/gtk"]
  com --> osx["src/osx"]
  cm["CMakeLists.txt"] --> com
  samples["samples"] --> inc
  tests["tests"] --> inc
```

## Essayer
Aucune commande dans le README ; les instructions de compilation sont par plateforme dans `docs/`.

## Coût et pièges
Gratuit, y compris en usage commercial selon le README : licence wxWidgets, une LGPL modifiée.
Le catalogue ne détecte aucune licence : lire le texte avant de redistribuer. C++98 et XP demandent la branche 3.2.

## Ce que ce n'est pas
Ce n'est pas un framework web ou mobile.
Le support commercial est à part.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : interfaces de bureau en C++, alors que tes outils data se font plutôt en Python ou sur le web.

