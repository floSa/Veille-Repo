# CrestApps/laravel-code-generator

> Laravel code generator: controllers, views, routes and migrations, for PHP developers.

## The problem
Writing a Laravel model's full CRUD by hand is repetitive.

## What it actually does
Artisan commands (`create:scaffold`, `create:controller`, `create:views`...) fill stub templates from a JSON resource file, written by hand or read from the database. It also generates validation forms, translations, APIs and API documentation.

## How it is wired
```mermaid
flowchart TD
  A["CodeGeneratorServiceProvider.php"] --> B["CreateScaffoldCommand.php"]
  C["MysqlParser.php"] --> D["ResourceFileCreateCommand.php"]
  D --> E["Models/Resource.php"]
  B --> F["CreateViewsCommand.php"]
  F --> G["HtmlGenerators/StandardHtml.php"]
  G --> H["templates/default"]
```

## Trying it
```bash
composer require crestapps/laravel-code-generator --dev
php artisan create:scaffold [model-name]
```

## Cost and gotchas
Free. Archived repository: no more fixes and no guaranteed compatibility with recent Laravel versions. Requires PHP and Composer.

## What it is not
Not an AI generator: it fills fixed templates. Does not replace reviewing the generated code.

## Alternatives
No alternative named in the README.

## For you
Ignore: archived and Laravel-centered, unrelated to a data / AI / MLOps profile.
