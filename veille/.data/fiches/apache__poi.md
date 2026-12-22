---
schema: 1
depot: apache/poi
source_readme_sha: 2e1372fee02cd66e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: surveiller
---

# apache/poi

> **Bibliothèque Java** pour lire et écrire les fichiers Microsoft Office, pour les développeurs JVM.

## Le problème
Les formats Office binaires et OOXML sont complexes à analyser ou produire à la main.

## Ce que ça fait vraiment
Lit et écrit Excel (HSSF, XSSF, SXSSF), PowerPoint et Word.
Gère aussi Outlook, Visio, Publisher et le système de fichiers OLE2.
L'API Excel est la plus aboutie ; Word et PowerPoint sont encore en cours de travail selon le README.

## Comment c'est branché
```mermaid
flowchart TD
  POI["poi - POIFS HSSF"] --> SCR["poi-scratchpad - binaires Word Visio"]
  POI --> OOX["poi-ooxml - XSSF XWPF XSLF"]
  OOX --> LITE["poi-ooxml-lite"]
  OOX --> FULL["poi-ooxml-full"]
  INT["poi-integration"] --> TD["test-data"]
  FUZZ["poi-fuzz"] --> TD
```

## Essayer
```bash
./gradlew jar
```

## Coût et pièges
Java 11 requis pour la branche trunk (6.0.0), Java 8 pour les versions 4 et 5. La licence n'est pas identifiée au catalogue : vérifier le fichier du dépôt.

## Ce que ce n'est pas
Pas une bibliothèque Python.
Pas un moteur Office : la couverture varie selon le format et le composant.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si une chaîne d'ingestion tourne sur la JVM : utile pour extraire des classeurs et documents Office, inutile dans un projet Python pur.

