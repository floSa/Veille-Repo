---
schema: 1
depot: irssi/scripts.irssi.org
source_readme_sha: 2a90358824a27987
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# irssi/scripts.irssi.org

> **Dépôt des scripts du client IRC Irssi, publié sur scripts.irssi.org.**

## Le problème
Les extensions d'Irssi éparpillées sont difficiles à trouver et à vérifier.

## Ce que ça fait vraiment
Rassemble des scripts Perl et Python dans `scripts`.
Des scripts de `_testing` les contrôlent et extraient leurs métadonnées.
Un site Jekyll les publie en catalogue.

## Comment c'est branché
```mermaid
flowchart TD
  PL["scripts/*.pl"] --> RT["run-test.zsh"]
  RT --> REP["script_check_report.markdown"]
  US["update-scripts-yaml.pl"] --> DAT["_data/scripts.yaml"]
  DAT --> IDX["index.html"]
  LAY["_layouts/default.html"] --> IDX
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit ; il faut Irssi.
Aucune licence déclarée pour le dépôt : vérifier celle de chaque script.

## Ce que ce n'est pas
Pas le client Irssi.
Le README ne couvre que la numérotation des versions.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : scripts IRC, sans usage data.

