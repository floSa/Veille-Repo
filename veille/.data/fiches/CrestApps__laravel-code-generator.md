---
schema: 1
depot: CrestApps/laravel-code-generator
source_readme_sha: 7fd2ae239d79c98f
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [archivé, mainteneur unique]
verdict: ignorer
---

# CrestApps/laravel-code-generator

> Générateur de code Laravel : contrôleurs, vues, routes et migrations, pour développeurs PHP.

## Le problème
Écrire à la main le CRUD complet d'un modèle Laravel est répétitif.

## Ce que ça fait vraiment
Des commandes artisan (`create:scaffold`, `create:controller`, `create:views`...) remplissent des templates stub à partir d'un fichier de ressource JSON, écrit à la main ou lu depuis la base. Génère aussi formulaires de validation, traductions, API et documentation d'API.

## Comment c'est branché
```mermaid
flowchart TD
  A["CodeGeneratorServiceProvider.php"] --> B["CreateScaffoldCommand.php"]
  C["MysqlParser.php"] --> D["ResourceFileCreateCommand.php"]
  D --> E["Models/Resource.php"]
  B --> F["CreateViewsCommand.php"]
  F --> G["HtmlGenerators/StandardHtml.php"]
  G --> H["templates/default"]
```

## Essayer
```bash
composer require crestapps/laravel-code-generator --dev
php artisan create:scaffold [model-name]
```

## Coût et pièges
Gratuit. Dépôt archivé : plus de correctifs ni de compatibilité garantie avec les versions récentes de Laravel. Nécessite PHP et Composer.

## Ce que ce n'est pas
Pas un générateur par IA : il remplit des templates fixes. Ne remplace pas la revue du code généré.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : archivé et centré sur Laravel, sans lien avec un profil data / IA / MLOps.

