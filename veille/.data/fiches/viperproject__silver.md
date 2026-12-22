---
schema: 1
depot: viperproject/silver
source_readme_sha: 90ea1e7773a20b8a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# viperproject/silver

> **Langage de vérification intermédiaire** du projet Viper, pour chercheurs en vérification formelle.

## Le problème
Les outils de vérification ont besoin d'un langage commun entre programmes sources et solveurs.
Sans lui, chaque outil réinvente sa traduction.

## Ce que ça fait vraiment
Définit le langage Silver du projet Viper de l'ETH Zurich.
Le code principal est dans `src/main`, couvert par une large suite de tests dans `src/test`.
La syntaxe est documentée en LaTeX et la coloration fournie pour LaTeX et des éditeurs.

## Comment c'est branché
```mermaid
flowchart TD
SBT["build.sbt"] --> MAIN["src/main"]
PLUG["project/plugins.sbt"] --> SBT
MAIN --> TEST["src/test"]
SYN["documentation/syntax"] --> MAIN
MAIN --> HL["util/highlighting"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide de démarrage de Viper.

## Coût et pièges
Chaîne Scala et sbt à prévoir, hors des listes de prérequis habituelles.
Licence MPL-2.0 : copyleft au niveau du fichier.

## Ce que ce n'est pas
Pas un vérificateur complet prêt à l'emploi à lui seul.
Le README est très court.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car la vérification formelle de programmes est loin d'un profil data et MLOps.

