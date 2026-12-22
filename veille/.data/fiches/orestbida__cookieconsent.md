---
schema: 1
depot: orestbida/cookieconsent
source_readme_sha: d3bb044ddb43b73f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# orestbida/cookieconsent

> **Bannière de consentement** en JavaScript pur, pour sites web soumis au RGPD.

## Le problème
Un site qui dépose des cookies doit recueillir et mémoriser le consentement, par catégorie.

## Ce que ça fait vraiment
D'après l'architecture : une API initialise la configuration, charge les traductions, affiche les modales de consentement et de préférences, enregistre les choix en cookie et active les scripts des services acceptés.

## Comment c'est branché
```mermaid
flowchart TD
  api["api.js"] --> conf["config-init.js"]
  api --> lang["language.js"]
  api --> modals["modals/index.js"]
  modals --> consent["consentModal.js"]
  api --> cookies["cookies.js"]
  api --> scripts["scripts.js"]
```

## Essayer
Aucune commande documentée ; démo et documentation en ligne.

## Coût et pièges
Gratuit, licence MIT. Le README renvoie tout le détail à cookieconsent.orestbida.com.

## Ce que ce n'est pas
Pas une garantie de conformité juridique : la configuration et le blocage effectif des scripts restent à ta charge. Pas un service hébergé de preuve de consentement, d'après la fiche.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu publies un site avec traceurs : c'est du front web, pas de la data.

