---
schema: 1
depot: google/styleguide
source_readme_sha: 1caced48cf6d3fec
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: adopter
---

# google/styleguide

> **Conventions de code** de Google par langage, pour les équipes qui veulent un style commun.

## Le problème
Sans règles partagées, chaque fichier a son style et les revues tournent au débat de goût.

## Ce que ça fait vraiment
Un index de guides : Python, Shell, R, C++, Java, Go, TypeScript, JSON, Markdown, entre autres.
Des fichiers de configuration d'éditeur (Eclipse, Emacs, Vim) accompagnent certains guides.
Quelques guides (Angular, Dart, Kotlin) sont hébergés ailleurs.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> PY["pyguide.md"]
  R --> SH["shellguide.md"]
  R --> RG["Rguide.md"]
  R --> CPP["cppguide.html"]
  R --> J["jsoncguide.html"]
  JS["jsguide.js"] --> T["styleguide.js"]
```

## Essayer
Aucune commande documentée : on lit le guide du langage voulu.

## Coût et pièges
Gratuit. Le README annonce CC-By 3.0 pour les guides et Apache 2.0 pour les exemples de code.

## Ce que ce n'est pas
Pas un linter : rien n'est appliqué automatiquement. Ces règles répondent aux besoins de Google, certaines sont arbitraires.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter comme base : les guides Python et Shell évitent d'inventer des conventions pour un dépôt ML partagé.

