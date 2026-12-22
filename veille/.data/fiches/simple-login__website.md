---
schema: 1
depot: simple-login/website
source_readme_sha: 9e3737534206cac7
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# simple-login/website

> **Site vitrine Hugo** du service d'alias e-mail SimpleLogin.

## Le problème
Présenter le produit, sa FAQ, ses tarifs et son blog en une vingtaine de langues.

## Ce que ça fait vraiment
Site statique Hugo : contenus dans `content`, FAQ et tarifs dans `data`, traductions dans `i18n`, gabarits dans `layouts`, déploiement par Netlify.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config.yaml"] --> IDX["layouts/index.html"]
  DATA["data/faq"] --> IDX
  I18N["i18n/en.yaml"] --> HEAD["partials/header.html"]
  BLOG["content/blog"] --> SINGLE["blog/single.html"]
  CFG --> NET["netlify.toml"]
```

## Essayer
```bash
hugo server
```
Hugo v0.92.1 requis ; site local sur le port 1313.

## Coût et pièges
Gratuit. Version ancienne de Hugo imposée et aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas le code du service d'alias ni du fournisseur d'identité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : page marketing ; pour les alias, c'est le produit qu'il faut évaluer, pas ce dépôt.

