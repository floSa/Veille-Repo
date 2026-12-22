---
schema: 1
depot: adonovan/gopl.io
source_readme_sha: f19d999e81b85e32
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, licence à clauses commerciales]
verdict: ignorer
---

# adonovan/gopl.io

> **Programmes d'exemple du livre The Go Programming Language, classés par chapitre.**

## Le problème
Lire un livre de programmation sans pouvoir exécuter ses exemples limite l'apprentissage.

## Ce que ça fait vraiment
Un dossier par chapitre, de `ch1` à `ch13`, et un sous-dossier par programme : bases, méthodes et interfaces, concurrence, tests et bas niveau.

## Comment c'est branché
```mermaid
flowchart TD
  c1["ch1/helloworld"] --> c5["ch5/findlinks3"]
  c5 --> c7["ch7/eval"]
  c7 --> c8["ch8/crawl3"]
  c8 --> c9["ch9/memo5"]
  c9 --> c11["ch11/word2"]
  c7 --> c12["ch12/sexpr"]
```

## Essayer
```bash
export GOPATH=$HOME/gobook
go get gopl.io/ch1/helloworld
$GOPATH/bin/helloworld
```

## Coût et pièges
Le README annonce CC BY-NC-SA 4.0 (pas d'usage commercial) alors que GitHub ne détecte aucune licence. Les commandes `go get` avec GOPATH sont d'une ancienne époque de Go.

## Ce que ce n'est pas
Pas le livre lui-même ni du code à réutiliser en production.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu apprends Go avec ce livre.

