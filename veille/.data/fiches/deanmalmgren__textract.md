---
schema: 1
depot: deanmalmgren/textract
source_readme_sha: 6c70badbe4c33ada
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# deanmalmgren/textract

> **Bibliothèque Python** qui extrait le texte de nombreux formats de documents.

## Le problème
Chaque format (PDF, DOCX, image, audio) demande son propre outil et sa propre façon de l'appeler.
Il faut sinon écrire un aiguillage à la main avant toute analyse.

## Ce que ça fait vraiment
Une entrée en ligne de commande (`cli.py`) ou l'API Python choisit un analyseur d'après l'extension.
Chaque analyseur de `textract/parsers` s'appuie sur des outils externes via `utils.py`.
Les tests comparent le texte obtenu à des fichiers de référence.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["textract/cli.py"] --> INIT["textract/__init__.py"]
  INIT --> PINIT["parsers/__init__.py"]
  PINIT --> PDF["pdf_parser.py"]
  PINIT --> DOCX["docx_parser.py"]
  PINIT --> IMG["image.py"]
  PINIT --> AUD["audio.py"]
  PDF --> UTILS["parsers/utils.py"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie vers la documentation complète.

## Coût et pièges
Gratuit, mais les analyseurs dépendent de programmes système à installer selon les formats.
61 issues ouvertes au catalogue.

## Ce que ce n'est pas
Pas un extracteur de structure : il rend du texte, sans garantie sur les tableaux ni la mise en page.
Le README lui-même est quasiment vide, avec des badges vers Travis CI.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À garder en tête pour une ingestion de documents hétérogènes en RAG, après un essai sur tes propres fichiers car la mise en page n'est pas promise.

