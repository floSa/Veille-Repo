---
schema: 1
depot: effekt-lang/effekt
source_readme_sha: 8d139eff2e730f1d
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# effekt-lang/effekt

> **Langage de recherche** à effets et handlers, au compilateur écrit en Scala.

## Le problème
Les langages à gestionnaires d'effets exigent souvent des concepts lourds pour exprimer les effets.

## Ce que ça fait vraiment
Propose un langage à effets qui vise des concepts plus légers, avec plusieurs runtimes (JavaScript, LLVM, Chez).
Des études de cas et une visite du langage servent de documentation.

## Comment c'est branché
```mermaid
flowchart TD
  sbt["build.sbt"] --> shared["effekt/shared"]
  shared --> jvm["effekt/jvm"]
  shared --> js["effekt/js"]
  shared --> common["libraries/common"]
  common --> llvm["libraries/llvm"]
  pos["examples/pos"] --> shared
```

## Essayer
Aucune commande documentée dans le README ; l'installation est décrite sur le site du projet.

## Coût et pièges
Gratuit. Le compilateur est en Scala, donc une JVM est à prévoir.

## Ce que ce n'est pas
Pas un langage établi pour la production.
Le README ne détaille ni installation ni bibliothèques.

## Alternatives
- Aucune nommée dans le README.

## Pour toi
Ignorer : sujet de théorie des langages, sans écosystème utile à un travail data ou IA.

