---
schema: 1
depot: brucemiller/LaTeXML
source_readme_sha: e179818df1989f1e
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# brucemiller/LaTeXML

> **Convertisseur TeX et LaTeX** vers XML, HTML, MathML, ePub ou JATS.

## Le problème
Un document LaTeX ne se publie pas tel quel sur le web avec des formules structurées.

## Ce que ça fait vraiment
Interprète TeX et LaTeX avec des bindings Perl et produit du XML, puis du HTML ou du MathML.
Des tests comparent chaque `.tex` à son `.xml` attendu.

## Comment c'est branché
```mermaid
flowchart TD
  L["bin/latexml"] --> PM["lib/LaTeXML.pm"]
  C["bin/latexmlc"] --> PM
  PM --> CORE["Core.pm"]
  CORE --> B["lib/LaTeXML/ bindings"]
  T["t/ tests"] --> CORE
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Écrit en Perl. Licence à lire dans le fichier dédié ; 357 tickets ouverts.

## Ce que ce n'est pas
Ce n'est pas un compilateur PDF.

## Alternatives
Aucune citée dans le README.

## Pour toi
À garder en tête pour préparer un corpus scientifique, car il conserve la structure des formules.

