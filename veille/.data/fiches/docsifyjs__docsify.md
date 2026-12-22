---
schema: 1
depot: docsifyjs/docsify
source_readme_sha: 429de872840bed23
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# docsifyjs/docsify

> **Générateur** de sites de documentation qui convertit du Markdown directement dans le navigateur.

## Le problème
Publier quelques pages de documentation impose souvent une chaîne de build et des fichiers générés.

## Ce que ça fait vraiment
Un routeur lit l'adresse, charge le fichier Markdown et le convertit en HTML côté client.
Aucun fichier HTML statique n'est produit.
Recherche plein texte par extension, plusieurs thèmes, émojis et API de greffons.
Un serveur statique ou GitHub Pages suffit.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.js"] --> D["Docsify.js"]
  D --> R["router"]
  R --> F["fetch/index.js"]
  F --> C["compiler.js"]
  D --> P["plugins"]
  C --> T["themes"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie au modèle prêt à l'emploi, au tutoriel et à Docsify CLI.

## Coût et pièges
Gratuit, MIT. Le rendu dépend de JavaScript chez le lecteur.

## Ce que ce n'est pas
Pas un générateur statique : le référencement et la lecture sans JavaScript en pâtissent.
Pas un outil de documentation d'API extraite du code.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Solution rapide pour publier la documentation d'un petit projet data sur GitHub Pages sans build.

