---
schema: 1
depot: theachoem/storypad
source_readme_sha: 73fa25d706f9fcbb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# theachoem/storypad

> **Journal** intime mobile gardant les données sur l'appareil, pour qui tient un journal.

## Le problème
Les applications de journal centralisent souvent des écrits privés chez un éditeur.

## Ce que ça fait vraiment
Fil chronologique avec texte riche, photos, humeurs, étiquettes et recherche.
Verrou par code ou biométrie, synchronisation Google Drive privée et export local.
Flutter en MVVM avec Provider et base ObjectBox ; options Pro en achat unique.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> VIEWS["lib/views"]
  VIEWS --> PROV["lib/providers"]
  PROV --> CORE["lib/core"]
  VIEWS --> EDIT["packages/storypad_editor"]
  VIEWS --> WID["lib/widgets"]
  TRAD["translations"] --> VIEWS
```

## Essayer
```sh
bin/dev --community
bin/dev --community-ios
bin/dev --community-macos
```

## Coût et pièges
Base gratuite, StoryPad Pro payant une fois. Compiler demande Flutter 3.29.0, Java 21 pour Android et Ruby 3.3.5 pour iOS.

## Ce que ce n'est pas
Pas un outil de prise de notes collaboratif.
La mention de confidentialité ne dit rien du chiffrement des sauvegardes.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer pour ton métier ; il peut seulement servir d'exemple de structure MVVM en Flutter si tu dois faire du mobile.

