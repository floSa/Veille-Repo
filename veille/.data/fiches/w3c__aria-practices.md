---
schema: 1
depot: w3c/aria-practices
source_readme_sha: 60e9518c4dba41cd
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# w3c/aria-practices

> **Guide officiel des motifs WAI-ARIA** accessibles, avec exemples pour développeurs web.

## Le problème
Rendre un composant interactif accessible au clavier et aux lecteurs d'écran est facile à rater.

## Ce que ça fait vraiment
Publie l'APG : pour chaque motif, une page de règles et des exemples HTML, CSS et JavaScript.
Chaque exemple est vérifié par des tests.
Linters HTML, CSS et JavaScript obligatoires pour contribuer.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["package.json"] --> RSP["respec-config.js"]
  RSP --> PAT["content/patterns"]
  ARIA["common/script/aria.js"] --> PAT
  PAT --> TST["test/tests"]
  TST --> UT["test/util assertions"]
  PKG --> LNK["scripts/link-checker.js"]
```

## Essayer
```bash
npm install
npm run lint:html
npm test
```

## Coût et pièges
Rien à installer pour lire le guide en ligne. Les contributions demandent Node.js et un JDK.
Les tests ouvrent plusieurs fenêtres de navigateur.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de composants à importer.

## Alternatives
Aucune citée dans le README.

## Pour toi
À garder en référence si tu construis une interface de démonstration ou un tableau de bord, car c'est la source du W3C.

