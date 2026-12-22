---
schema: 1
depot: mdn/translated-content-de
source_readme_sha: fc4b87386bb7813a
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

# mdn/translated-content-de

> **Traduction allemande de MDN Web Docs**, pour les traducteurs et contributeurs germanophones.

## Le problème
La documentation web de référence doit être traduite et vérifiée par une équipe dédiée.

## Ce que ça fait vraiment
Contient les pages en allemand sous files/de.
Des scripts et un lint contrôlent locale, URL et Markdown avant relecture.
Les tâches se trouvent avec le label l10n-de.

## Comment c'est branché
```mermaid
flowchart TD
  contrib["CONTRIBUTING.md"] --> files["files/de"]
  hook[".lefthook.yml"] --> lint["markdownlint"]
  lint --> files
  loc["check-document-locale.js"] --> files
  url["check-url-locale.js"] --> files
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Lecture gratuite. Vérifier la licence avant de réutiliser le texte, par exemple dans un corpus.

## Ce que ce n'est pas
Ce n'est pas le contenu anglais de référence.
Ce n'est pas un logiciel.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf contribution en allemand : pour consulter MDN, le site suffit.

