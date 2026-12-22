---
schema: 1
depot: ryoppippi/ccusage
source_readme_sha: 44565c25ed8434f7
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# ryoppippi/ccusage

> **Rapports d'usage et de coût** des outils de codage IA à partir de leurs journaux locaux.

## Le problème
On ignore souvent combien de tokens et d'argent consomment les assistants de code.

## Ce que ça fait vraiment
D'après le code : un noyau Rust lit les journaux via des adaptateurs, est compilé en binaires par plateforme et distribué par une CLI dans `apps/ccusage`. Le README lui-même ne fait que renvoyer vers un autre fichier.

## Comment c'est branché
```mermaid
flowchart TD
  AD["rust/adapters"] --> CR["rust/crates"]
  CR --> PK["packages binaires"]
  PK --> APP["apps/ccusage"]
  NX["flake.nix"] --> APP
  APP --> DOC["docs/guide"]
```

## Essayer
Aucune commande documentée dans le README fourni.

## Coût et pièges
Outil local ; la licence n'est pas identifiée par GitHub, à lire avant intégration. Les coûts affichés viennent des journaux, pas de la facture.

## Ce que ce n'est pas
Pas un limiteur de dépenses ni un tableau de bord d'équipe d'après la fiche disponible.

## Alternatives
Non documenté.

## Pour toi
À surveiller et tester, car suivre la consommation de tes agents de code est directement utile, après lecture de la documentation complète.

