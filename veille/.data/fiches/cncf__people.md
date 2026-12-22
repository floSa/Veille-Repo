---
schema: 1
depot: cncf/people
source_readme_sha: b9e5f0daad92d952
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# cncf/people

> **Données des personnes et des droits d'accès GitHub de la fondation CNCF.**

## Le problème
Tenir à jour les annuaires de cncf.io et les droits sur les dépôts de l'organisation à la main est source d'erreurs.

## Ce que ça fait vraiment
`people.json` alimente les listes du site (ambassadeurs, équipes, comités).
`config.yaml` définit dépôts, équipes et permissions, appliqués par Sheriff après fusion.
Les changements passent par pull request.

## Comment c'est branché
```mermaid
flowchart TD
  P["people.json"] --> S["schema.json"]
  M["Makefile"] --> S
  M --> Y[".yamllint"]
  Y --> C["config.yaml"]
  P --> W["site cncf.io"]
  C --> SH["Sheriff apply"]
```

## Essayer
Aucune commande documentée : on modifie `people.json` ou `config.yaml` puis on ouvre une PR.

## Coût et pièges
Gratuit (MIT). `formation` n'est pas récursif, et renommer certaines équipes casse des consommateurs externes.
Ne pas utiliser `settings.yml` au niveau d'un dépôt : Sheriff l'écrase.

## Ce que ce n'est pas
Pas un logiciel : c'est un registre de données et de configuration.
Les entrées contiennent des données personnelles.

## Alternatives
- cncf/sheriff : le moteur qui applique les permissions, à regarder si c'est le mécanisme qui t'intéresse.

## Pour toi
Ignorer, hors contribution CNCF ; le modèle de droits GitHub déclaratif reste une idée utile pour du MLOps d'équipe.

