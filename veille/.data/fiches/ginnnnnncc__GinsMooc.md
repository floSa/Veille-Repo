---
schema: 1
depot: ginnnnnncc/GinsMooc
source_readme_sha: b424d1143d8bc367
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# ginnnnnncc/GinsMooc

> **Extension de triche** qui fournit les réponses aux évaluations du MOOC universitaire chinois.

## Le problème
Les étudiants peinent à répondre aux quiz et à noter leurs pairs dans les délais. L'extension automatise ces étapes.

## Ce que ça fait vraiment
Interroge un service de réponses pour les questions à choix, vrai ou faux, à trous et courtes, sur quiz, devoirs et examens. Note et commente automatiquement les devoirs des pairs. Un site Vue affiche aussi les questions.

## Comment c'est branché
```mermaid
flowchart TD
  MF["manifest.json"] --> MN["extension/src/main.ts"]
  MN --> MO["plugins/mooc.ts"]
  MO --> AA["plugins/apiAccess.ts"]
  RT["src/router/index.ts"] --> VW["views/MoocTest.vue"]
  VW --> SC["SingleChoice.vue"]
  AA --> VW
```

## Essayer
Aucune commande documentée : télécharger la release, la décompresser et la charger en mode développeur dans Edge ou Chrome.

## Coût et pièges
Gratuit, dépendant d'un service distant. Utiliser cet outil à un examen relève de la fraude académique. Les cours SPOC ne sont pas pris en charge.

## Ce que ce n'est pas
Ce n'est pas un outil d'apprentissage. La mise à jour des cours est manuelle, à la demande, par un seul auteur, et aucune licence n'est déclarée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : fraude aux évaluations, sans licence et sans valeur technique à réutiliser.

