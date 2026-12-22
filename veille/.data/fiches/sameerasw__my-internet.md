---
schema: 1
depot: sameerasw/my-internet
source_readme_sha: 99a3abbdd222e09b
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante, mainteneur unique]
verdict: ignorer
---

# sameerasw/my-internet

> **Feuilles de style CSS** par site pour le navigateur Zen, avec transparence et moins de distractions.

## Le problème
Les sites imposent leur apparence, peu compatible avec un navigateur transparent.

## Ce que ça fait vraiment
Fournit un fichier CSS par site, qui ajoute la transparence, retire des distractions et ajoute quelques fonctions.
Un script regénère le catalogue `styles.json`.

## Comment c'est branché
```mermaid
flowchart TD
  sites["websites/*.css"] --> upd["update-styles-json.mjs"]
  map["css-mapping.json"] --> upd
  upd --> styles["styles.json"]
  styles --> user["Zen Browser"]
  ff["firefox/userChrome.css"] --> user
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Les thèmes peuvent casser quand un site change ; le volume d'issues ouvertes est élevé.

## Ce que ce n'est pas
Pas une extension de blocage de publicités.
Le README est très court et renvoie ailleurs pour la mise en place.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : personnalisation visuelle de navigateur, sans lien avec la data ou l'IA.

