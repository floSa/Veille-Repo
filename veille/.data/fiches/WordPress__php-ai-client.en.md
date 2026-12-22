# WordPress/php-ai-client

> **PHP SDK with a uniform API for querying several generative AI providers.**

## The problem
Each model provider has its own API, and the PHP ecosystem lacks a common layer.

## What it actually does
Generates text, images and embeddings through a fluent interface, with explicit or automatic model choice. Embeddings require naming the model. PSR-14 events allow logging. Usable outside WordPress.

## How it is wired
```mermaid
flowchart TD
  AIC["src/AiClient.php"] --> BLD["src/Builders"]
  BLD --> MSG["src/Messages"]
  BLD --> RES["ModelResolver.php"]
  RES --> REG["ProviderRegistry.php"]
  REG --> ABS["AbstractProvider.php"]
  ABS --> RSL["src/Results"]
```

## Trying it
```bash
composer require wordpress/php-ai-client
```

## Cost and gotchas
PHP project and provider API keys, billed by usage. The documentation is announced as incomplete.

## What it is not
It is not a WordPress plugin nor an agent framework. It hosts no model.

## Alternatives
None named in the README.

## For you
Skip unless you have a PHP backend, since in Python you already have the providers' SDKs; the rule on embeddings remains a good idea.
