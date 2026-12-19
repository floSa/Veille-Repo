---
schema: 1
depot: anthropics/formal-math
source_readme_sha: 29e410c1f9336fed
ecrite_le: 2026-12-19
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# anthropics/formal-math

> Formalisations Lean 4 vérifiées par machine, publiées par Anthropic, pour mathématiciens et chercheurs en preuve formelle.

## Le problème
Des résultats annoncés dans des articles de recherche sont longs à vérifier à la main ; une preuve vérifiée par machine élimine ce doute.

## Ce que ça fait vraiment
Six projets Lake autonomes : zeta23, 3sum-apsp, eth, vp-vnp, lattices, isp-hilbert-spaces. Chacun a son énoncé (Challenge.lean), sa preuve (Solution.lean) et sa configuration comparator. La CI vérifie `lake build` sans `sorry` hors énoncés, puis le contrôle du registre Palomar. Plusieurs projets sont attribués à Claude ; les résultats annoncés sont ceux du README, non vérifiés ici.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  CH["Challenge.lean"] --> CMP["comparator.json"]
  SOL["Solution.lean"] --> LB["lake build"]
  LB --> CI["lean-projects.yml"]
  CMP --> CHK["comparator-check.sh"]
  CI --> CHK
  CHK --> OK["Your solution is okay!"]
```

## Essayer
```bash
cd <sous-dossier> && bash ../.github/scripts/comparator-check.sh
```
Le README précise de construire depuis le sous-dossier du projet ; la commande `lake build` y est citée comme critère de la CI.

## Coût et pièges
Gratuit. Chaque projet épingle sa version de Lean et de Mathlib, donc plusieurs chaînes d'outils à installer. Ressources nécessaires : non documentées. Licence non déclarée dans le catalogue.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque réutilisable : ce sont des preuves. `lattices/` n'est pas soumis à Palomar pour l'instant.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : référence pour voir un usage de Lean en CI, mais sans utilité directe pour un travail data / IA courant.

