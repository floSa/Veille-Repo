---
schema: 1
depot: reveny/Android-Native-Root-Detector
source_readme_sha: cf63efdbd4f8dd65
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante, mainteneur unique]
verdict: ignorer
---

# reveny/Android-Native-Root-Detector

> **Application Android** qui détecte si l'appareil est rooté, au moyen de code natif.

## Le problème
Savoir si un téléphone est rooté n'est pas visible directement.

## Ce que ça fait vraiment
Le README dit seulement que l'outil détecte le root et se télécharge dans les releases.
Le code tient dans un module `app`, et `update.json` sert à signaler les nouvelles versions.
Les méthodes de détection ne sont pas documentées.

## Comment c'est branché
```mermaid
flowchart TD
  set["settings.gradle"] --> mod["app/build.gradle"]
  libs["libs.versions.toml"] --> mod
  mod --> src["app/src"]
  pro["proguard-rules.pro"] --> src
  src --> upd["update.json"]
```

## Essayer
Aucune commande documentée : télécharger la dernière version dans les releases.

## Coût et pièges
Gratuit. On installe un APK d'un auteur individuel sans description de ce qu'il collecte.

## Ce que ce n'est pas
Ce n'est pas un outil pour rooter.
Le résultat n'est pas une garantie de sécurité : les limites de détection ne sont pas décrites.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : sans rapport avec la data et trop peu documenté pour servir de référence.

