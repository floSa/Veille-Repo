---
schema: 1
depot: orderedlist/minimal
source_readme_sha: a3cd98a575ac362c
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# orderedlist/minimal

> **Thème statique** épuré pour GitHub Pages, fourni en HTML et CSS bruts.

## Le problème
Présenter un projet sur GitHub Pages sans concevoir sa mise en page.

## Ce que ça fait vraiment
Fournit la page HTML et les styles du thème « minimal » de GitHub Pages.
La coloration syntaxique est assurée par Pygments côté GitHub Pages.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.html"] --> ST["styles.css"]
  IDX --> PY["pygment_trac.css"]
  IDX --> SC["scale.fix.js"]
  RD["README.md"] -.-> IDX
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Aucune licence déclarée selon le catalogue et dernier push en 2023.

## Ce que ce n'est pas
Pas un générateur de site ni une documentation complète.
Le README ne décrit ni configuration ni personnalisation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : README trop mince et thème figé ; pour documenter un projet, un générateur de documentation est plus adapté.

