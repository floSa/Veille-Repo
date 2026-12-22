---
schema: 1
depot: joomla/joomla-cms
source_readme_sha: e22d02dfeeed9fbf
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# joomla/joomla-cms

> **Système de gestion de contenu** en PHP pour construire des sites et des applications web.

## Le problème
Gérer articles, catégories, traductions et droits d'un site sans CMS oblige à tout redévelopper.

## Ce que ça fait vraiment
Gère les articles, catégories, champs personnalisés, associations de langues et historique des révisions.
Ajoute bannières, indexation de recherche, journaux d'actions et configuration.
Offre un cache fichier ou Memcached.
Ce dépôt contient les sources de Joomla 6.x, pas un paquet installable.

## Comment c'est branché
```mermaid
flowchart TD
  ADM["Administrateur"] --> MVC["BaseController.php"]
  MVC --> CONTENT["com_content"]
  MVC --> CAT["com_categories"]
  MVC --> FIND["com_finder"]
  MVC --> CONF["com_config"]
  CACHE["CacheStorage.php"] --> FILE["FileStorage.php"]
  CACHE --> MEM["MemcachedStorage.php"]
```

## Essayer
```bash
git clone https://github.com/joomla/joomla-cms.git
cd joomla-cms
git checkout 6.2-dev
composer install
npm ci
```

## Coût et pièges
Il faut un serveur PHP avec MySQL, MariaDB ou PostgreSQL, plus Composer et Node.js pour partir des sources. Pour un usage normal, prendre le paquet sur downloads.joomla.org.

## Ce que ce n'est pas
Le dépôt n'est pas installable tel quel. Ce n'est pas un service hébergé : l'exploitation et les mises à jour sont à ta charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data ou IA : un CMS PHP généraliste n'apporte rien à l'entraînement, au déploiement de modèles ou aux pipelines.

