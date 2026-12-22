---
schema: 1
depot: github/relative-time-element
source_readme_sha: 0bf98f225432bf47
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# github/relative-time-element

> Élément web qui affiche une date localisée ou relative, mise à jour dans le navigateur.

## Le problème
Un HTML mis en cache ne peut pas adapter les dates au fuseau et à la langue du visiteur.

## Ce que ça fait vraiment
La balise `relative-time` lit l'attribut `datetime` et remplace le texte via les API `Intl`.
Formats relatif, date ou durée, avec seuil, précision et fuseau réglables.
Sans JavaScript, le texte par défaut reste affiché.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.ts"] --> DEF["define.ts"]
  DEF --> RTE["relative-time-element.ts"]
  RTE --> DUR["duration.ts"]
  RTE --> ICA["intl-cache.ts"]
  DUR --> PON["duration-format-ponyfill.ts"]
```

## Essayer
```bash
npm install @github/relative-time-element
```

## Coût et pièges
Gratuit, MIT. Les anciens navigateurs demandent un polyfill `Intl`.

## Ce que ce n'est pas
Pas une bibliothèque de manipulation de dates.
Plusieurs formats sont dépréciés.

## Alternatives
- local_time : composant de Basecamp dont il s'inspire.
- jquery-timeago : ancienne option jQuery.

## Pour toi
À ignorer : utile seulement si tu écris une interface web avec des horodatages.

