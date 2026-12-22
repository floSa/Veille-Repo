---
schema: 1
depot: ucb-bar/berkeley-hardfloat
source_readme_sha: 3ff63f4962e69576
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# ucb-bar/berkeley-hardfloat

> **Unités de calcul flottant paramétrables écrites en Chisel pour concepteurs de puces.**

## Le problème
Concevoir une unité flottante correcte, dénormalisés compris, est long et délicat.

## Ce que ça fait vraiment
Fournit multiplication-addition fusionnée, conversions entier-flottant et entre précisions. Les unités travaillent sur un format interne « recodé » avec un bit d'exposant supplémentaire pour traiter les sous-normaux.

## Comment c'est branché
```mermaid
flowchart TD
  RF["rawFloatFromFN.scala"] --> MA["MulAddRecFN.scala"]
  RF --> DS["DivSqrtRecFN_small.scala"]
  MA --> RA["RoundAnyRawFNToRecFN.scala"]
  DS --> RA
  RA --> FR["fNFromRecFN.scala"]
  FT["FMATester.scala"] --> MA
```

## Essayer
```bash
make
```

## Coût et pièges
Les tests demandent berkeley-testfloat-3. La licence n'est pas reconnue par GitHub.

## Ce que ce n'est pas
Les auteurs préviennent : travail en cours, possiblement avec des bugs et non optimisé. Ce n'est pas une bibliothèque logicielle de calcul.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf conception matérielle d'accélérateurs : c'est du RTL, pas de l'outillage ML.

