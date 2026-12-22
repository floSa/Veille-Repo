---
schema: 1
depot: iho-ohi/S-164-Sub-Group
source_readme_sha: 842eff495804ab17
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence non déclarée]
verdict: ignorer
---

# iho-ohi/S-164-Sub-Group

> **Jeux de test S-100 et manuel S-164**, pour les éditeurs de systèmes de cartographie marine.

## Le problème
Valider un système conforme aux normes S-100 exige des données de référence et une procédure commune.

## Ce que ça fait vraiment
Rassemble des données de test, des clés, des certificats et des catalogues.
Le manuel est écrit en AsciiDoc dans manual/dev.
Les versions intermédiaires sont publiées dans les releases.

## Comment c'est branché
```mermaid
flowchart TD
  STG["data/Staging"] --> EXS["data/ExchangeSets"]
  CAT["data/Catalogues"] --> EXS
  EXS --> DEV["manual/dev"]
  DEV --> DOC["manual/docs"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Les données de staging servent uniquement aux tests et ne font pas autorité. Aucune licence déclarée.

## Ce que ce n'est pas
Ce ne sont pas des cartes utilisables pour naviguer.
Ce n'est pas la norme S-101 ni S-98, suivies ailleurs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : données de conformité hydrographique, non destinées à l'entraînement ou à l'analyse générale.

