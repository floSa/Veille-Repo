---
schema: 1
depot: WordPress/WordPress
source_readme_sha: 5b00b0334b0c04cd
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# WordPress/WordPress

> Système de gestion de contenu PHP pour publier et gérer un site web.

## Le problème
Publier un site sans coder demande une interface d'administration, des thèmes et un stockage des contenus.

## Ce que ça fait vraiment
Installation en cinq minutes : dépose les fichiers, ouvre `wp-admin/install.php`, renseigne la base de données. Mise à jour automatique ou manuelle. Une API de plugins permet d'étendre le cœur sans le modifier. Le README liste les ressources (HelpHub, forums, blog).

## Comment c'est branché
```mermaid
flowchart TD
  B["Navigateur"] --> WS["Serveur web et PHP"]
  WS --> IX["index.php"]
  IX --> WI["wp-includes : cœur"]
  IX --> WA["wp-admin"]
  WI --> DB["Base MySQL"]
  WI --> TH["wp-content : thèmes et plugins"]
```

## Essayer
```bash
# Dans le navigateur :
# wp-admin/install.php
# wp-admin/update-core.php
```

## Coût et pièges
Gratuit, mais exige PHP 7.4 ou plus (8.3 recommandé) et MySQL 5.5.5 ou plus (ou MariaDB), hors liste de prérequis. Licence détectée « non identifiée » par GitHub. Ne pas modifier le cœur.

## Ce que ce n'est pas
Pas un outil data/IA. Le dépôt est le cœur de la distribution ; thèmes, plugins et hébergement viennent d'ailleurs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un CMS PHP sans lien avec ton travail data/IA/MLOps.

