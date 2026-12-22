---
schema: 1
depot: zh-google-styleguide/zh-google-styleguide
source_readme_sha: 4de80a8ca4571442
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# zh-google-styleguide/zh-google-styleguide

> **Traduction chinoise** des guides de style de code de Google, non officielle.

## Le problème
Les lecteurs sinophones manquent d'une version dans leur langue des conventions de Google.

## Ce que ça fait vraiment
Traduit huit guides : C++, Objective-C, Python, Shell, JavaScript, TypeScript, HTML/CSS et Java.
Écrit en reStructuredText, assemblé par Sphinx en HTML, CHM ou PDF.
Publié sur ReadTheDocs.

## Comment c'est branché
```mermaid
flowchart TD
  conf["conf.py"] --> idx["index.rst"]
  idx --> cont["contents.rst"]
  cont --> py["google-python-styleguide"]
  cont --> cpp["google-cpp-styleguide"]
  rtd[".readthedocs.yaml"] --> conf
```

## Essayer
Aucune commande documentée : lecture en ligne sur ReadTheDocs.

## Coût et pièges
Gratuit, mais aucune licence déclarée. Dernier push en mars 2025 : la traduction peut retarder sur l'original.

## Ce que ce n'est pas
Pas un projet Google ni un outil de vérification de code.
Uniquement en chinois.

## Alternatives
Les guides officiels en anglais de Google, renvoyés par le README, sont la source à préférer.

## Pour toi
À ignorer : sauf équipe sinophone, les guides anglais et un linter automatique font mieux l'affaire.

