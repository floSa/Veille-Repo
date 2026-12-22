# googleapis/google-api-php-client-services

> **The generated PHP classes for the Google APIs, to be used with their client.**

## The problem
Writing by hand the classes for hundreds of Google APIs would be untenable and quickly outdated.

## What it actually does
Provides one service class per API and its models, generated from Google's descriptions.
Updated automatically every day and tagged every week.
Installed as a dependency of the Google API PHP client.

## How it is wired
```mermaid
flowchart TD
  D["descriptions d'API Google"] --> G["generator/src"]
  G --> S["src : classes de service"]
  C["composer.json"] --> A["autoload.php"]
  A --> S
  T["tests/ServiceTest.php"] --> S
```

## Trying it
No documented command. Installs via Composer with Google API PHP Client.

## Cost and gotchas
The Google APIs called may be billed and require an account.
Very large volume of code.

## What it is not
It is not the recommended choice for Google Cloud: the README first points to the Google Cloud packages.
It is not used on its own.

## Alternatives
- Google Cloud packages: recommended libraries when they exist for the desired API.

## For you
Skip, since data or AI work goes through the Python clients or the Google Cloud packages.
