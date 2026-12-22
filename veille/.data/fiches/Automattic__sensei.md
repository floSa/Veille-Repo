---
schema: 1
depot: Automattic/sensei
source_readme_sha: 33b58e4aeaa6d970
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# Automattic/sensei

> Plugin WordPress pour créer et vendre des cours en ligne avec quiz et suivi des élèves.

## Le problème
WordPress ne gère pas nativement les cours, les inscriptions ni la progression. Il faut un système de formation dédié.

## Ce que ça fait vraiment
Gère cours, leçons, quiz, inscriptions et rapports de progression, avec l'éditeur de blocs.
Propose un mode d'apprentissage sans distraction, l'accès invité et l'aperçu côté élève.
La vente, les quiz chronométrés et les groupes avancés sont dans Sensei Pro.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["sensei-lms.php"] --> INC["includes"]
  INC --> BLK["includes/blocks"]
  INC --> ADM["includes/admin"]
  INC --> DP["includes/data-port"]
  INC --> TPL["templates"]
  THM["themes/sensei-course-theme"] --> TPL
  UT["tests/unit-tests"] --> INC
```

## Essayer
Aucune commande documentée : installation depuis l'admin WordPress (Plugins, Add New, rechercher « Sensei LMS ») ou dépôt du dossier dans `wp-content/plugins/`.

## Coût et pièges
Il faut un site WordPress (PHP) et son hébergement. La version gratuite est limitée : la monétisation passe par Sensei Pro, payant.

## Ce que ce n'est pas
Ce n'est pas une plateforme autonome ni une bibliothèque réutilisable hors WordPress. Le dépôt cumule plus de 700 issues ouvertes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : un LMS pour WordPress n'apporte rien à un travail data, IA ou MLOps, sauf si tu vends des formations.

