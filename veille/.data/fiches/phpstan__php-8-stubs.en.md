# phpstan/php-8-stubs

> **PHP 8 stubs extracted from php-src**, used by PHPStan to know the native signatures.

## The problem
A static analyzer needs to know the signatures of native classes and functions per version.
Writing them by hand leads to errors.

## What it actually does
Provides stubs for PHP 8.0 to 8.5, annotated with the versions where items were added and removed.
Covers the core, 69 extensions and 6 SAPIs.
A script extracts them; daily continuous integration publishes versions.

## How it is wired
```mermaid
flowchart TD
  EXT["extractor/extract.php"] --> SZ["stubs/Zend"]
  EXT --> SE["stubs/ext"]
  EXT --> SS["stubs/sapi"]
  SZ --> MAP["Php8StubsMap.php"]
  SE --> MAP
  SS --> MAP
```

## Trying it
No shell command documented; usage is in PHP with the Php8StubsMap class.

## Cost and gotchas
PHP required. The stubs folder carries its own PHP-3.01 license, distinct from the repository's MIT license.

## What it is not
It is not an analyzer: it is PHPStan's raw material.
It is not hand-written code.

## Alternatives
No alternative named in the README.

## For you
Skip: useful only for PHP tooling, not for a data or ML stack.
