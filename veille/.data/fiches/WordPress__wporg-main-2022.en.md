# WordPress/wporg-main-2022

> **Block theme** of the WordPress.org site, with its local development environment.

## The problem
The site's pages have to be versioned while remaining editable in the editor.

## What it actually does
Child theme made of HTML templates, PHP patterns and custom blocks.
An hourly action converts published pages into patterns and opens a pull request.
Environment via wp-env (Docker) or WordPress Playground.

## How it is wired
```mermaid
flowchart TD
F["functions.php"] --> INC["inc"]
TH["theme.json"] --> T["templates"]
T --> P["patterns"]
EX["export-content/index.php"] --> P
ENV[".wp-env.json"] --> SET["env/setup.sh"]
SET --> F
```

## Trying it
```bash
npm install
composer install
npm run setup:tools
npx wp-env start
npm run setup:wp
```

## Cost and gotchas
Docker, Composer and SVN; `npx wp-env clean all` erases the local content.
Merging a PR deploys nothing: a sync script is required.

## What it is not
Not a theme designed for your site.
No licence declared in the catalogue.

## Alternatives
None named in the README.

## For you
Skip, as this is the internal theme of one specific site.
