---
schema: 1
depot: whatwg/html
source_readme_sha: a36af09bcf4ed023
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: ignorer
---

# whatwg/html

> **Dépôt de la norme HTML**, pour les implémenteurs de navigateurs et contributeurs.

## Le problème
Sans norme commune, les navigateurs interpréteraient les pages différemment.

## Ce que ça fait vraiment
Le texte entier de la spécification tient dans le fichier source.
Un Makefile le transforme en page publiée, avec des brouillons de relecture datés.
Les tests vivent à part, dans web-platform-tests.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> SRC["source"]
  SRC --> HD["html-dfn.js"]
  HD --> LF["link-fixup.js"]
  MK --> RD["review-drafts"]
  SRC --> ST["styles.css"]
  SRC --> DM["demos"]
```

## Essayer
Aucune commande dans le README : voir le guide de contribution.

## Coût et pièges
Gratuit. Fichier source trop gros pour le blame de GitHub : passer par searchfox.

## Ce que ce n'est pas
Pas un tutoriel HTML ni une bibliothèque.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : document normatif, à consulter seulement pour trancher un détail de parsing web.

