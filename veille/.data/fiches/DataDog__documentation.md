---
schema: 1
depot: DataDog/documentation
source_readme_sha: affe477c0d3e02d8
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# DataDog/documentation

> **Sources du site** de documentation Datadog, pour les utilisateurs et contributeurs de la plateforme.

## Le problème
Corriger ou suivre une documentation de produit est difficile sans accès à ses sources.

## Ce que ça fait vraiment
Contient les pages Markdown publiées avec Hugo sur docs.datadoghq.com.
Accepte les corrections par pull request, relues par des humains.
La fusion dans `master` déclenche un déploiement d'environ 35 minutes. Une partie Astro est plus récente.

## Comment c'est branché
```mermaid
flowchart TD
  C["hugo/content"] --> L["hugo/layouts"]
  D["hugo/data"] --> L
  S["shared/i18n"] --> L
  S --> A["astro/src"]
  H[".husky"] --> C
  CI[".gitlab-ci.yml"] --> E["hugo/e2e"]
```

## Essayer
Aucune commande dans le README, qui renvoie à un guide de build séparé.

## Coût et pièges
Lire est gratuit, mais Datadog est un service payant. Les employés doivent nommer leurs branches avec un `/`, sinon la CI échoue.

## Ce que ce n'est pas
Pas le code de l'agent ni du produit Datadog. Les descriptions de PR générées par IA sont mal vues.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : on consulte le site publié ; ne cloner que si tu utilises Datadog et veux corriger une page.

