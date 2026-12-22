---
schema: 1
depot: tylercamp/palcalc
source_readme_sha: 7ab1f2d5f5a1e577
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# tylercamp/palcalc

> **Calculateur Windows d'arbres d'élevage Palworld à partir de ta sauvegarde.**

## Le problème
Trouver à la main la suite de croisements vers une créature précise est combinatoire.

## Ce que ça fait vraiment
Lit les sauvegardes Steam, Xbox ou serveur.
Construit des arbres multigénérations et les compare selon les probabilités d'héritage, pas le nombre d'étapes.
Estime la durée et localise chaque créature.
Fonctionne en local, sans droits administrateur.

## Comment c'est branché
```mermaid
flowchart TD
  SR["SaveReader"] --> UI["PalCalc.UI"]
  GD["GenDB"] --> MDL["Model"]
  MDL --> SV["BreedingSolver.cs"]
  SV --> PR["ResultPruning"]
  SV --> TR["BreedingTree.cs"]
  TR --> UI
```

## Essayer
Aucune commande documentée. Télécharger et lancer `PalCalc.UI.exe`.

## Coût et pièges
Windows et .NET 9 requis ; l'antivirus peut gêner l'exécutable autonome.
La sauvegarde Xbox doit d'abord être synchronisée sur le PC.

## Ce que ce n'est pas
Pas un modificateur de sauvegarde ni une triche : il lit et calcule.
Sans intérêt hors Palworld.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer pour l'usage ; le solveur avec élagage de résultats reste un bel exemple de recherche combinatoire.

