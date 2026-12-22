---
schema: 1
depot: github/gemoji
source_readme_sha: fa3319ef087ff77c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# github/gemoji

> **Bibliothèque Ruby** reliant noms d'emoji et caractères Unicode, pour les applications web.

## Le problème
Convertir des codes comme `:cat:` en caractères exige une table à jour.

## Ce que ça fait vraiment
Charge `db/emoji.json` et expose chaque entrée par alias ou par caractère.
Permet d'ajouter des emoji personnalisés avec leurs images.

## Comment c'est branché
```mermaid
flowchart TD
  GEM["lib/gemoji.rb"] --> EMO["lib/emoji.rb"]
  EMO --> CHR["emoji/character.rb"]
  EMO --> JSON["db/emoji.json"]
  PARSE["emoji-test-parser.rb"] --> DUMP["db/dump.rb"]
  DUMP --> JSON
  ET["test/emoji_test.rb"] --> EMO
```

## Essayer
```ruby
gem 'gemoji'
Emoji.find_by_alias("cat").raw
```

## Coût et pièges
Gratuit, Ruby requis. Les images des emoji personnalisés sont à fournir.

## Ce que ce n'est pas
Pas un paquet d'images ni un sélecteur d'interface.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ruby et emoji : à ignorer, hormis son fichier JSON si tu nettoies du texte.

