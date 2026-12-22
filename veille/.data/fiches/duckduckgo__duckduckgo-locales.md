---
schema: 1
depot: duckduckgo/duckduckgo-locales
source_readme_sha: d9ddcdb2d3506bcc
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# duckduckgo/duckduckgo-locales

> **Fichiers de traduction PO** de duckduckgo.com, pour les traducteurs et la communauté.

## Le problème
Maintenir la cohérence d'une interface dans une centaine de locales est lourd.

## Ce que ça fait vraiment
Un fichier `duckduckgo.pot` liste les textes sources, et chaque locale a son `.po`.
Un script Node importe les traductions du service Smartling.
Des tests Perl vérifient format et marques.

## Comment c'est branché
```mermaid
flowchart TD
  POT["duckduckgo.pot"] --> FR["fr_FR duckduckgo.po"]
  POT --> DE["de_DE duckduckgo.po"]
  SM["smartling-config.json"] --> AD["adapt-translations-from-smartling.js"]
  AD --> FR
  T2["t/02-format.t"] --> FR
  TR["t/trademark.t"] --> FR
```

## Essayer
Pour les employés DuckDuckGo :
```bash
node ./adapt-translations-from-smartling.js
```

## Coût et pièges
Gratuit à consulter. Aucune licence déclarée, donc réutilisation des traductions non autorisée par défaut. Les grandes langues passent par un service professionnel.

## Ce que ce n'est pas
Ce n'est pas le code du moteur de recherche.
Ce n'est pas un corpus parallèle sous licence libre.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : tentant comme corpus multilingue, mais sans licence il n'est pas exploitable.

