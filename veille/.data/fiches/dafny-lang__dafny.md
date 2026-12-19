---
schema: 1
depot: dafny-lang/dafny
source_readme_sha: 3cb0aa9e6b115a0c
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# dafny-lang/dafny

> Langage de programmation vérifié, qui prouve que le code respecte ses spécifications, pour logiciels critiques.

## Le problème
Les tests ne trouvent pas tous les bogues tardifs ; on veut une preuve que le code respecte sa spécification.

## Ce que ça fait vraiment
On écrit code et spécifications (pré et postconditions, invariants, preuves) dans le même langage. Le vérificateur signale les erreurs pendant la frappe et montre des contre-exemples. Le code se compile vers C#, Go, Python, Java ou JavaScript. Supporte classes, traits, types inductifs et lambdas.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  S["Code + spécifications Dafny"] --> V["Vérificateur"]
  V --> K["Erreurs et contre-exemples"]
  S --> C["Compilateur"]
  C --> T["C#, Go, Python, Java, JavaScript"]
  I["Extension VS Code"] --> S
```

## Essayer
Aucune commande documentée : le README renvoie à l'installation de l'extension Visual Studio Code ou du CLI, via le site de documentation.

## Coût et pièges
Gratuit. Courbe d'apprentissage : il faut écrire des spécifications et des invariants. Licence présente mais non identifiée par GitHub. 1 482 issues ouvertes.

## Ce que ce n'est pas
Pas un linter ni un outil de test : il prouve des propriétés que tu écris. La preuve ne couvre que ce que la spécification dit.

## Alternatives
Le README cite des influences (Coq, VeriFast, Eiffel) mais pas d'alternatives à adopter à la place.

## Pour toi
À surveiller : pertinent pour du code critique (algorithmes, protocoles), peu pour des pipelines data ou ML courants.

