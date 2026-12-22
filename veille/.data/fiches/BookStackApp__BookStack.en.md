# BookStackApp/BookStack

> **Self-hosted documentation platform** organized in books, chapters and pages, for teams.

## The problem
Team knowledge gets scattered across files and chat tools, with no structure or permissions.

## What it actually does
Organizes content into books, chapters and pages, with a simple editor, permissions, search, comments, images, exports, an API, MFA and login through identity providers. Built on Laravel and PHP.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> L["LoginService.php"]
  U --> P["PageController.php"]
  P --> E["Entity.php"]
  E --> DB["Base de données"]
  U --> S["SearchRunner.php"]
  S --> IX["SearchIndex.php"]
  P --> IM["ImageStorage.php"]
```

## Trying it
No command documented in the README, which points to the installation guide and a demo.

## Cost and gotchas
Free under MIT. You have to host PHP and a database and take care of security updates. The PHP requirement is not in the prerequisites list.

## What it is not
Not a platform extensible to other uses, by deliberate choice. It is not a site generator built from Markdown in Git.

## Alternatives
Not documented.

## For you
Worth watching if the team lacks a wiki that non-developers can use; otherwise documentation in Git is enough.
