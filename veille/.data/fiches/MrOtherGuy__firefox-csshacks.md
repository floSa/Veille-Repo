---
schema: 1
depot: MrOtherGuy/firefox-csshacks
source_readme_sha: 57e90a4edbeb9a67
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# MrOtherGuy/firefox-csshacks

> **Collection de feuilles CSS** pour modifier l'interface de Firefox et ses pages.

## Le problème
Firefox n'offre pas de réglage pour beaucoup de détails d'interface.

## Ce que ça fait vraiment
Styles `chrome` pour `userChrome.css` et `content` pour `userContent.css`, combinables par `@import`.
`tags.csv` alimente une page de navigation par catégorie.

## Comment c'est branché
```mermaid
flowchart TD
  X1["userChrome_example.css"] --> C1["chrome/*.css"]
  X2["userContent_example.css"] --> T1["content/*.css"]
  K1["tags.csv"] --> K2["index.html"]
  K2 --> K3["selector.js"]
  C1 --> K1
  T1 --> K1
```

## Essayer
```bash
git clone https://github.com/MrOtherGuy/firefox-csshacks.git chrome
```

## Coût et pièges
Activer `toolkit.legacyUserProfileCustomizations.stylesheets`. Testé surtout sous Windows 10.

## Ce que ce n'est pas
Pas une extension ni un thème complet ; les fichiers de thème sont en grande partie obsolètes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Confort de navigateur, sans lien avec la data.

