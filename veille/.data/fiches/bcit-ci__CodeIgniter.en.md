# bcit-ci/CodeIgniter

> **PHP MVC framework**, legacy version 3, for maintaining existing websites.

## The problem
Writing a PHP site from scratch means redoing routing, data access and sessions.

## What it actually does
`index.php` boots the core, and the router picks a controller based on `config/routes.php`.
The loader provides libraries, helpers and database access with a query builder.
The resulting view is sent by the output class.

## How it is wired
```mermaid
flowchart TD
  IX["index.php"] --> CI["system/core/CodeIgniter.php"]
  CI --> RT["Router.php"]
  CF["config/routes.php"] --> RT
  RT --> CT["application/controllers"]
  CT --> LD["Loader.php"]
  LD --> DB["database/DB_driver.php"]
  CT --> OP["Output.php"]
```

## Trying it
No command documented in the README; it points to the user guide.

## Cost and gotchas
Free, MIT. PHP 5.6 or newer recommended. Maintenance branch, mostly security fixes.

## What it is not
Not the current version of the framework: that is CodeIgniter 4.
Not a choice for a new project.

## Alternatives
- CodeIgniter 4: the recent version, to be preferred for any new development.

## For you
Skip, since it is a legacy PHP branch unrelated to data; only an existing site to maintain would justify looking into it.
