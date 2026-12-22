---
schema: 1
depot: iancanderson/ingreedy
source_readme_sha: 94d28ddead23c0f0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# iancanderson/ingreedy

> **Analyse une ligne de recette Ruby en quantité, unité et ingrédient.**

## Le problème
Les listes d'ingrédients sont du texte libre.
On ne peut ni les additionner ni les convertir telles quelles.

## Ce que ça fait vraiment
`Ingreedy.parse` extrait montant, unité et ingrédient.
Les montants deviennent des rationnels, ou restent tels que saisis en option.
Dictionnaires ajoutables pour d'autres langues.

## Comment c'est branché
```mermaid
flowchart TD
  IN["lib/ingreedy.rb"] --> ROOT["root_parser.rb"]
  ROOT --> ING["ingreedy_parser.rb"]
  ING --> AM["amount_parser.rb"]
  AM --> RAT["rationalizer.rb"]
  DIC["dictionary.rb"] --> EN["en.yml"]
  ING --> MAP["unit_variation_mapper.rb"]
  MAP --> DIC
```

## Essayer
```bash
rspec spec
```

## Coût et pièges
Gratuit, mais il faut Ruby. Aucun push depuis 2022.

## Ce que ce n'est pas
Ce n'est pas un modèle de langage : c'est un analyseur à dictionnaires.
Une langue non fournie doit être décrite à la main.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : Ruby et non entretenu, même si l'approche peut inspirer un parseur en Python.

