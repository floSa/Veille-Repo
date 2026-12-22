# Intervention/image

> **Image processing** in PHP with a single interface over GD, Imagick or libvips.

## The problem
Each PHP image extension has its own verbose API.

## What it actually does
Reads, resizes, composes and encodes images with a fluent interface.
Interchangeable drivers, animated images supported.
Framework-independent.

## How it is wired
```mermaid
flowchart TD
  CMP["composer.json"] --> ITF["src/Interfaces"]
  ITF --> MOD["src/Modifiers"]
  ITF --> DRV["src/Drivers"]
  MOD --> DRV
  COL["src/Colors"] --> DRV
  UT["tests/Unit"] --> DRV
```

## Trying it
```bash
composer require intervention/image
```

## Cost and gotchas
PHP 8.3 or later, Mbstring and an image extension (GD, Imagick or libvips).

## What it is not
Not a computer vision tool.
Useless outside PHP.

## Alternatives
None named in the README.

## For you
Skip it: a PHP library, while your image work is done in Python.
