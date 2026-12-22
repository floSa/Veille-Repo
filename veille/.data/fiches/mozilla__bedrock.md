---
schema: 1
depot: mozilla/bedrock
source_readme_sha: d3425374d33dba15
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# mozilla/bedrock

> **Code source de mozilla.org**, site Django utile à ses contributeurs.

## Le problème
Un grand site institutionnel traduit demande un socle maintenable pour ses pages et ses langues.

## Ce que ça fait vraiment
Projet Django qui route vers des applications mozorg et firefox.
Rend les pages avec les traductions Fluent, compile le front avec webpack, se teste avec Playwright.

## Comment c'est branché
```mermaid
flowchart TD
  M["manage.py"] --> U["bedrock/urls.py"]
  U --> MZ["bedrock/mozorg"]
  U --> FX["bedrock/firefox"]
  MZ --> L["lib/l10n_utils"]
  L --> T["l10n/"]
  WP["webpack.config.js"] --> MZ
```

## Essayer
Aucune commande documentée dans le README ; voir la documentation du projet.

## Coût et pièges
Gratuit. La mise en route est décrite hors README, avec Docker d'après le dépôt.

## Ce que ce n'est pas
Ce n'est pas un CMS réutilisable clé en main : c'est le site de Mozilla.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, sauf pour étudier un site Django internationalisé à grande échelle.

