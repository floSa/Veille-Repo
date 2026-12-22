# joomla/joomla-cms

> PHP **content management system** for building websites and web applications.

## The problem
Managing a site's articles, categories, translations and permissions without a CMS means redeveloping everything.

## What it actually does
Manages articles, categories, custom fields, language associations and revision history.
Adds banners, search indexing, action logs and configuration.
Offers a file or Memcached cache.
This repository contains the sources of Joomla 6.x, not an installable package.

## How it is wired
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

## Trying it
```bash
git clone https://github.com/joomla/joomla-cms.git
cd joomla-cms
git checkout 6.2-dev
composer install
npm ci
```

## Cost and gotchas
You need a PHP server with MySQL, MariaDB or PostgreSQL, plus Composer and Node.js to start from the sources. For normal use, take the package from downloads.joomla.org.

## What it is not
The repository is not installable as is. It is not a hosted service: operation and updates are your responsibility.

## Alternatives
No alternative named in the README.

## For you
Skip for a data or AI profile: a general-purpose PHP CMS brings nothing to training, model deployment or pipelines.
