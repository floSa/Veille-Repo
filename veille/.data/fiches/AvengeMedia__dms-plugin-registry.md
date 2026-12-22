---
schema: 1
depot: AvengeMedia/dms-plugin-registry
source_readme_sha: 308f966977db22b3
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# AvengeMedia/dms-plugin-registry

> **Registre communautaire** des plugins et thèmes du shell de bureau Dux (DMS) pour Linux.

## Le problème
Les extensions d'un shell de bureau sont éparpillées entre de nombreux auteurs.
Sans registre, il faut les chercher une par une et deviner leurs dépendances.

## Ce que ça fait vraiment
Chaque plugin ou thème est décrit par un petit fichier JSON dans `plugins/` ou `themes/`.
Le README est généré depuis `README_TEMPLATE.md`, avec auteur, compositeurs et dépendances.
Un site statique marmite publie le catalogue et un module Nix permet l'installation.
On installe depuis les réglages de DMS, par la commande `dms` ou par clonage.

## Comment c'est branché
```mermaid
flowchart TD
CO["CONTRIBUTING.md"] --> PL["plugins/*.json"]
PL --> RT["README_TEMPLATE.md"]
RT --> RM["README.md"]
PL --> CN["site/content"]
CN --> MY["site/marmite.yaml"]
NM["nix/module.nix"] --> PF["nix/plugins-prefetch.json"]
PF --> PL
```

## Essayer
```bash
dms plugins install {plugin-name}
dms restart
```

## Coût et pièges
Certains plugins demandent des dépendances à installer à la main, et ceux d'un monorepo se copient par sous-dossier.
Des plugins tiers ne sont pas pris en charge par l'équipe DMS : à vos risques.

## Ce que ce n'est pas
Pas le shell lui-même ni un code de plugin unique : c'est un index.
Aucune licence déclarée pour le registre.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si tu utilises DMS sur Linux, car rien ne touche au travail data ou IA hormis quelques widgets de quotas d'API.

