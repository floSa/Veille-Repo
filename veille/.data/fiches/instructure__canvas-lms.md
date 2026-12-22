---
schema: 1
depot: instructure/canvas-lms
source_readme_sha: 06016966fbcc5c98
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# instructure/canvas-lms

> **Plateforme de gestion de cours en ligne** (LMS) pour les établissements d'enseignement.

## Le problème
Gérer cours, devoirs, notes et fichiers d'un établissement avec des outils séparés devient vite ingérable.

## Ce que ça fait vraiment
Cours et inscriptions, devoirs, quiz, remises et évaluation par les pairs.
Carnet de notes assemblé à partir de requêtes ciblées.
Gestion et aperçu de fichiers, contrôles d'accessibilité.
Intégrations LTI avec des outils externes et rapports d'activité.

## Comment c'est branché
```mermaid
flowchart TD
  INS["Instructor"] --> GB["useGradebookQuery.tsx"]
  GB --> SUB["submissions_controller.rb"]
  GB --> ASS["controllers/quizzes"]
  PRE["usePreviewHandler.ts"] --> GET["useGetFile.ts"]
  GET --> API["files_controller.rb"]
  PV["useQueryPageViewsPaginated.ts"] --> FMT["utils.tsx"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie au wiki (Quick Start et Production Start).

## Coût et pièges
Gratuit, sous AGPL-3.0. Besoin réel : une application Ruby avec front React, à héberger et exploiter soi-même.

## Ce que ce n'est pas
Ce n'est pas un outil qu'on installe en une commande pour quelques élèves.
Le README ne décrit ni architecture ni prérequis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : logiciel d'établissement scolaire, hors du périmètre data, IA et MLOps.

