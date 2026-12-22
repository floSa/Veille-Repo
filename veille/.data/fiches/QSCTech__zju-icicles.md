---
schema: 1
depot: QSCTech/zju-icicles
source_readme_sha: d6b8cbbccb82b355
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# QSCTech/zju-icicles

> **Partage de supports de cours** de l'université du Zhejiang, par et pour ses étudiants.

## Le problème
Annales, manuels et conseils circulent de main en main et se perdent d'une promotion à l'autre.

## Ce que ça fait vraiment
Range par matière annales, fiches, devoirs et guides, surtout pour l'informatique.
Accepte les contributions par PR ou issue.
`mkdocs.yml` et `update.py` servent à générer un site de consultation.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> MK["mkdocs.yml"]
  UP["update.py"] --> MK
  MK --> S["cours système"]
  MK --> L["cours logiciel et données"]
  L --> ML["机器学习-图灵"]
```

## Essayer
Aucune commande documentée : on parcourt les dossiers.

## Coût et pièges
Gratuit mais volumineux. Les contributions sont en CC BY-NC-SA ; les autres documents restent à leurs auteurs.

## Ce que ce n'est pas
Pas une ressource réutilisable librement ni vérifiée : chacun juge de sa pertinence. Contenu en chinois et propre à une université.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : matière spécifique à un cursus chinois, avec des droits hétérogènes.

