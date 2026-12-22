---
schema: 1
depot: academind/react-native-practical-guide-code
source_readme_sha: 9edd69ddfe40661f
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# academind/react-native-practical-guide-code

> **Instantanés de code** et supports d'un cours React Native, pour les élèves qui le suivent.

## Le problème
En suivant un cours, on se bloque sur une erreur sans point de comparaison. Il faut un code de référence section par section.

## Ce que ça fait vraiment
Le dossier `code/` contient plusieurs instantanés de projet par section du cours.
`attachments/` donne les fichiers de départ et les annexes, `slides/` les PDF des diapositives.
Chaque instantané se lance séparément, surtout pour comparer avec son propre travail.

## Comment c'est branché
```mermaid
flowchart TD
  RM["README.md"] --> S04["code/04-deep-dive-real-app"]
  A01["attachments/01-getting-started"] --> S04
  A06["attachments/06-navigation"] --> S06["code/06-navigation"]
  S06 --> S07["code/07-redux-context"]
  S07 --> S09["code/09-user-input"]
  S09 --> S12["code/12-native-features"]
```

## Essayer
```bash
npm install
npm start
```
Depuis un sous-dossier d'instantané dans `code/`.

## Coût et pièges
Les URL de backend (Firebase par exemple) et les clés d'API sont à fournir soi-même. Des dépendances décalées peuvent provoquer des erreurs.

## Ce que ce n'est pas
Ce n'est pas un projet open source : la redistribution des supports est interdite et aucune licence n'est déclarée. Sans le cours, le contenu a peu de valeur.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Sans intérêt hors inscription au cours : c'est du développement mobile, sans lien avec la data ou le MLOps.

