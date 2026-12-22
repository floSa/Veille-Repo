---
schema: 1
depot: HigherOrderCO/Kind
source_readme_sha: 8b9f8406b05567e7
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# HigherOrderCO/Kind

> **Vérificateur de preuves minimal** écrit en Haskell, pour curieux de langages et de logique formelle.

## Le problème
Démontrer formellement des propriétés d'un programme demande un vérificateur de types dédié.

## Ce que ça fait vraiment
Réécriture en Haskell de l'ancienne version JavaScript. La commande `kind` vérifie et exécute des termes.
D'après le code : lecture, typage avec égalité et réduction, affichage, génération de JavaScript.

## Comment c'est branché
```mermaid
flowchart TD
  M["app/Main.hs"] --> CLI["src/Kind/CLI.hs"]
  CLI --> P["src/Kind/Parse.hs"]
  P --> C["src/Kind/Check.hs"]
  C --> E["src/Kind/Equal.hs"]
  E --> R["src/Kind/Reduce.hs"]
  R --> JS["src/Kind/CompileJS.hs"]
```

## Essayer
Aucune commande précise : le README dit de cloner et installer le projet, puis d'utiliser `kind`.

## Coût et pièges
Outillage Haskell à installer. Le README annonce un développement actif, mais le dernier push date de janvier 2025 et la documentation reste à écrire.

## Ce que ce n'est pas
Pas un assistant de preuve documenté ni stable. Les exemples sont sur KindBook, hors de ce dépôt.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : sans documentation ni activité récente, l'apprentissage coûterait plus que ce qu'on en tire pour de la data ou du MLOps.

