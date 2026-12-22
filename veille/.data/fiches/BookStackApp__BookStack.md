---
schema: 1
depot: BookStackApp/BookStack
source_readme_sha: 627585ac4c2e3c00
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# BookStackApp/BookStack

> **Plateforme de documentation** auto-hébergée en livres, chapitres et pages, pour équipes.

## Le problème
La connaissance d'équipe se disperse dans des fichiers et messageries, sans structure ni droits.

## Ce que ça fait vraiment
Organise le contenu en livres, chapitres et pages, avec éditeur simple, permissions, recherche, commentaires, images, exports, API, MFA et connexion via fournisseurs d'identité. Bâtie sur Laravel et PHP.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> L["LoginService.php"]
  U --> P["PageController.php"]
  P --> E["Entity.php"]
  E --> DB["Base de données"]
  U --> S["SearchRunner.php"]
  S --> IX["SearchIndex.php"]
  P --> IM["ImageStorage.php"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide d'installation et à une démo.

## Coût et pièges
Gratuit sous MIT. Il faut héberger PHP et une base de données et assurer les mises à jour de sécurité. Le besoin PHP n'est pas dans la liste des prérequis.

## Ce que ce n'est pas
Pas une plateforme extensible pour d'autres usages, c'est un choix assumé. Ce n'est pas un générateur de site à partir de Markdown dans Git.

## Alternatives
Non documenté.

## Pour toi
À surveiller si l'équipe manque d'un wiki accessible aux non-développeurs ; sinon la documentation dans Git suffit.

