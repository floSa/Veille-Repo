---
schema: 1
depot: 1c7/chinese-independent-developer
source_readme_sha: 035b2c3f0c6568de
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# 1c7/chinese-independent-developer

> **Une liste en chinois des projets publiés par des développeurs indépendants chinois.**

## Le problème
Il est difficile de savoir ce que construisent d'autres développeurs sur leur temps libre.
Les petits produits ont peu de visibilité.

## Ce que ça fait vraiment
Le README classe les projets par date d'ajout, avec auteur, statut et courte description.
Des sous-listes séparent les outils pour programmeurs, les jeux et les années antérieures.
Les ajouts se font par pull request ou issue ; un skill d'agent aide à traiter les contributions.

## Comment c'est branché
```mermaid
flowchart TD
  C["Contributeurs"] --> R["README.md"]
  S["SKILL.md"] --> P["precedents.md"]
  S --> REP["scripts/reply.py"]
  S --> R
  L[".agents/skills"] --> S
```

## Essayer
Aucune commande documentée : on parcourt la liste.

## Coût et pièges
La liste est gratuite, mais beaucoup de produits cités sont payants ou à crédits.
Certaines entrées concernent des outils de sécurité ou des services non vérifiés : prudence avant d'installer.

## Ce que ce n'est pas
Pas une sélection testée : les descriptions viennent des auteurs.
La version principale exclut les outils de développement, renvoyés vers une sous-liste.
Aucune licence n'est déclarée.

## Alternatives
Aucune liste alternative externe nommée ; le dépôt a ses propres sous-pages programmeurs et jeux.

## Pour toi
À ignorer : veille de produits grand public en chinois, avec peu de matière data ou IA exploitable.

