---
schema: 1
depot: erlsci/iso8601
source_readme_sha: e402f04b6aa2ea00
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# erlsci/iso8601

> **Bibliothèque Erlang** qui analyse et formate dates, durées et intervalles au standard ISO 8601.

## Le problème
Erlang manipule des tuples de dates, pas des chaînes ISO 8601.
Durées, intervalles et semaines ISO sont faciles à mal calculer.

## Ce que ça fait vraiment
Analyse et formate dates, durées et les quatre formes d'intervalles.
Ajoute jours, mois et années avec ramenée au dernier jour valide du mois.
Accepte les années étendues, y compris négatives via des fonctions dédiées, et valide le calendrier.

## Comment c'est branché
```mermaid
flowchart TD
  RC["rebar.config"] --> IE["src/iso8601.erl"]
  MK["Makefile"] --> RC
  MK --> CV["scripts/check_coverage.escript"]
  T1["test/iso8601_tests.erl"] --> IE
  T2["test/iso8601_doc_tests.erl"] --> IE
  T3["test/prop_iso8601.erl"] --> IE
```

## Essayer
Dépendance à ajouter dans `rebar.config` :
```bash
{iso8601, "~> 1.4"}
```

## Coût et pièges
Gratuit, MIT, il faut un projet Erlang. Les intervalles répétés ne sont pas gérés.
Les années étendues ne sont prises qu'au format avec tirets.

## Ce que ce n'est pas
Ce n'est pas une gestion de fuseaux : `format` étiquette le tuple comme UTC sans convertir.
`parse` arrondit ou tronque les fractions de seconde ; il faut `parse_exact` pour les garder.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer sauf projet Erlang : la bibliothèque est soignée mais hors d'une pile data en Python.

