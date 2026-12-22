---
schema: 1
depot: maxwai/NClientV3
source_readme_sha: a545c6523f03c519
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# maxwai/NClientV3

> **Client Android non officiel pour le site de mangas adultes NHentai.**

## Le problème
Le site se consulte mal depuis un navigateur mobile, sans téléchargement ni favoris pratiques.

## Ce que ça fait vraiment
Parcourt, cherche par mots ou étiquettes, inclut ou exclut des étiquettes.
Télécharge, met en favoris et verrouille l'application par code PIN.
C'est un fork de NClientV2.

## Comment c'est branché
```mermaid
flowchart TD
  sett["settings.gradle.kts"] --> appb["app/build.gradle.kts"]
  appb --> appsrc["app/src"]
  upd["scripts/update_tags.py"] --> tjson["data/tags.json"]
  tjson --> appsrc
  crow["crowdin.yml"] --> appsrc
```

## Essayer
Aucune commande documentée : installer l'APK des versions publiées.

## Coût et pièges
Gratuit. Android 8 minimum, avec un APK `pre28` séparé dont le support sera réduit. Contenu réservé aux adultes.

## Ce que ce n'est pas
Ce n'est pas une application officielle : un changement du site peut la casser. Aucun contenu n'est hébergé par le dépôt.

## Alternatives
Aucune alternative nommée dans le README, hors le projet d'origine NClientV2.

## Pour toi
Ignorer, car c'est une application de lecture pour adultes sans usage professionnel.

