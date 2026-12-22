---
schema: 1
depot: remnawave/panel
source_readme_sha: e2ba6eaab4e6f249
ecrite_le: 2026-12-22
nature: doc
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# remnawave/panel

> **Panneau de gestion de proxys** basé sur Xray-core ; ce dépôt porte sa documentation.

## Le problème
Administrer des proxys Xray par fichiers de configuration est fastidieux.

## Ce que ça fait vraiment
Le README ne dit qu'une phrase : un outil de gestion de proxys sur Xray-core.
D'après le code, le dépôt contient le site Docusaurus de documentation, pas le panneau.

## Comment c'est branché
```mermaid
flowchart TD
  docs["docs/install"] --> side["sidebars.ts"]
  feat["docs/features"] --> side
  side --> conf["docusaurus.config.ts"]
  comp["src/components"] --> conf
  conf --> dock["Dockerfile"]
  dock --> caddy["Caddyfile"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
AGPL-3.0. L'usage d'un proxy demande des serveurs à ta charge et peut être encadré selon le pays.

## Ce que ce n'est pas
Ce n'est pas le code du panneau lui-même.
Aucune fonction ni procédure n'est décrite dans le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : administration de proxys, sans rapport avec la data ou l'IA, et matière trop mince pour juger.

