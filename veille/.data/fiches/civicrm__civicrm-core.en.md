# civicrm/civicrm-core

> **Free CRM for associations and NGOs, standalone or integrated into a content management system.**

## The problem
Associations need to track members, contacts and campaigns, while commercial CRMs are designed for sales.

## What it actually does
Standalone PHP application or module for Backdrop, Drupal, Joomla and WordPress.
Entities are described in schemas then generated into code and SQL.
The v3 and v4 APIs serve forms, search and extensions.

## How it is wired
```mermaid
flowchart TD
  SCH["schema/Core"] --> XML["xml/GenCode.php"]
  XML --> CRM["CRM/Core"]
  CRM --> TPL["templates/CRM"]
  CIV["Civi/Core"] --> A4["Civi/Api4"]
  EXT["ext/afform"] --> A4
  A4 --> CRM
```

## Trying it
No command documented in the README: see civicrm.org/download.

## Cost and gotchas
Free, but you need PHP hosting and a SQL database. Paid support exists from service providers. The AGPL requires publishing modifications of an exposed service.

## What it is not
It is not a general-purpose commercial CRM. Bugs are reported on GitLab, not on GitHub.

## Alternatives
No alternative named in the README.

## For you
Skip, since it is non-profit business software, unless you have a specific assignment on an NGO's data.
