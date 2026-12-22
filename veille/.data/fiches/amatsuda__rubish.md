---
schema: 1
depot: amatsuda/rubish
source_readme_sha: 9caf5f4083451dc5
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: surveiller
---

# amatsuda/rubish

> **Shell Unix écrit en Ruby, compatible bash, pour développeurs qui mélangent shell et Ruby.**

## Le problème
Bash est pénible dès que la logique dépasse l'enchaînement de commandes.
Passer à un script Ruby fait perdre le confort du terminal interactif.

## Ce que ça fait vraiment
La syntaxe shell est analysée puis compilée en code Ruby exécuté par la VM.
On mêle commandes et Ruby : conditions `{ }`, blocs itérateurs, chaînage `ls().sort.uniq`.
Il complète les commandes à partir de leur `--help` et peut servir de shell de connexion.
Un mode restreint `-r` désactive l'intégration Ruby.

## Comment c'est branché
```mermaid
flowchart TD
  BN["bin/rubish"] --> EX["exe/rubish"]
  EX --> MAIN["lib/rubish.rb"]
  MAIN --> ARI["lib/rubish/arithmetic.rb"]
  MAIN --> AW["array_word.rb"]
  ARI --> EVAL["arithmetic_evaluator.rb"]
  TS["test/"] --> MAIN
```

## Essayer
```bash
brew tap amatsuda/rubish
brew install --HEAD rubish
rubish -c 'echo hello'
```

## Coût et pièges
Gratuit, mais il faut un Ruby installé ; Homebrew n'est documenté que pour macOS et n'installe que la version HEAD.
La compatibilité bash est annoncée par l'auteur, qui demande de signaler les scripts qui échouent.

## Ce que ce n'est pas
Pas une bibliothèque de scripting Ruby seule : c'est un shell complet.
La compatibilité totale avec bash est un objectif affiché, pas un résultat démontré par le README.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller seulement : utile si tu écris du Ruby, sinon ton stack data et Python n'y gagne rien.

