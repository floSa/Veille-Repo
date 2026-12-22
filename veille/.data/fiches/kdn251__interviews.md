---
schema: 1
depot: kdn251/interviews
source_readme_sha: 9ce7f5af2564d4af
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# kdn251/interviews

> **Solutions Java et rappels d'algorithmique pour préparer des entretiens de code.**

## Le problème
Réviser structures de données et algorithmes oblige à rassembler des ressources dispersées.
Sans exemples rangés par technique, on refait la recherche à chaque fois.

## Ce que ça fait vraiment
Le README résume structures de données, tris, graphes, masques de bits et notations de complexité.
Il liste juges en ligne, sites d'entraînement, cours vidéo et livres.
Le code regroupe des solutions autonomes en Java, classées par technique, par entreprise, par chapitre de livre et pour UVa.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> L["leetcode/"]
  R --> C["company/"]
  R --> T["cracking-the-coding-interview/"]
  R --> U["uva/"]
  L --> J["Java / JVM"]
  C --> J
```

## Essayer
Aucune commande documentée : on lit le README ou on ouvre un fichier Java dans un éditeur.

## Coût et pièges
Gratuit. Il faut une JVM pour exécuter les fichiers, sans outil de build ni tests.
Le README met en avant le service The Daily Byte du mainteneur.

## Ce que ce n'est pas
Ce n'est ni une bibliothèque ni une application.
Certains tableaux de complexité sont des résumés à vérifier avant de les répéter en entretien.
Le dernier push date de mai 2025.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : révision d'entretien en Java, peu utile au quotidien data ou MLOps où les entretiens se jouent plutôt en Python et en conception de systèmes.

