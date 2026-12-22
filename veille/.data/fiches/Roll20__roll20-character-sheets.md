---
schema: 1
depot: Roll20/roll20-character-sheets
source_readme_sha: 2e554293f14a0f20
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Roll20/roll20-character-sheets

> **Les feuilles de personnage communautaires utilisées par la table de jeu virtuelle Roll20.**

## Le problème
Chaque jeu de rôle a sa fiche, et les recréer chacun de son côté multiplie les doublons.

## Ce que ça fait vraiment
Rassemble plus de 800 feuilles, une par dossier, en HTML, CSS, image d'aperçu et `sheet.json`.
Certaines sont compilées depuis pug, stylus ou scss.
Les pull requests sont revues au moins chaque semaine et publiées sur Roll20.
Traductions via Crowdin.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["Ironsworn/src"] --> HTML["Ironsworn/Ironsworn.html"]
  SRC --> CSS["Ironsworn/Ironsworn.css"]
  APP["approved.yaml"] --> HTML
  CO["CODEOWNERS.json"] --> APP
  CW["crowdin.yml"] --> TR["Ironsworn/translations"]
  MK["Makefile"] --> SRC
```

## Essayer
```bash
gh pr create --template new_sheet.md
```

## Coût et pièges
Politique IA : le code peut être généré, mais les textes et visuels doivent être humains.

## Ce que ce n'est pas
Ce n'est pas une application autonome : les feuilles ne servent que sur Roll20.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf curiosité sur une politique de contribution assistée par IA, car c'est du contenu de jeu.

