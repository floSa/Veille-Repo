---
schema: 1
depot: jcomellas/getopt
source_readme_sha: e7c32fce667c27df
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# jcomellas/getopt

> **Module Erlang** d'analyse de ligne de commande à la syntaxe GNU getopt.

## Le problème
Analyser à la main les options courtes et longues d'un escript est répétitif et source d'erreurs.

## Ce que ça fait vraiment
Offre `parse`, `tokenize` et `usage` à partir d'une liste de spécifications d'options.
Convertit les arguments en types (entier, booléen, binaire), avec valeurs par défaut.
Gère les options positionnelles, `--`, les guillemets et les variables d'environnement.
Tout tient dans `src/getopt.erl`.

## Comment c'est branché
```mermaid
flowchart TD
  A["examples/ex1.erl"] --> B["src/getopt.erl"]
  C["test/getopt_test.erl"] --> B
  D["rebar.config"] --> B
  E["Makefile"] --> D
  F["src/getopt.app.src"] --> D
```

## Essayer
```bash
rebar3 compile
rebar3 eunit
```

## Coût et pièges
Gratuit. Erlang/OTP et rebar3 requis.
Un nombre négatif doit s'écrire `--increment=-100` ; pas d'expansion de jokers.

## Ce que ce n'est pas
Ce n'est pas un cadre de CLI avec sous-commandes documentées.
Les versions d'Erlang testées s'arrêtent à la 20 d'après le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors projet Erlang, car Python couvre déjà ce besoin dans ton métier.

