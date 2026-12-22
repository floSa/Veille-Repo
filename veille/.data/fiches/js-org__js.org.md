---
schema: 1
depot: js-org/js.org
source_readme_sha: fb833e4ec6ca93f8
ecrite_le: 2026-12-22
nature: service
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# js-org/js.org

> **Sous-domaines gratuits** .js.org pour les projets liés à l'écosystème JavaScript.

## Le problème
Un projet hébergé sur GitHub Pages a une adresse longue, et un domaine coûte.

## Ce que ça fait vraiment
Attribue un sous-domaine par pull request ajoutant une ligne au registre DNS du dépôt.
Fonctionne avec GitHub Pages ou tout hébergeur acceptant un CNAME.
Mise en ligne sous 24 heures environ.

## Comment c'est branché
```mermaid
flowchart TD
  A["README.md"] --> J["Pull request"]
  J --> D["cnames_active.js"]
  J --> E["ns_active.js"]
  F["records_restricted.js"] --> D
```

## Essayer
Aucune commande : ajouter un fichier CNAME à son site puis ouvrir une pull request.

## Coût et pièges
Gratuit, sous conditions d'usage ; il faut un compte GitHub.
Une demande peut être refusée ou à modifier.

## Ce que ce n'est pas
Pas pour les portfolios, pages personnelles ou pages vides.
Utiliser JavaScript ne suffit pas à être éligible.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : réservé à l'écosystème JavaScript, peu probable pour un projet Python ou ML.

