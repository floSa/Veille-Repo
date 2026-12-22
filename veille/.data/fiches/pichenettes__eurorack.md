---
schema: 1
depot: pichenettes/eurorack
source_readme_sha: 437f4a15b7683daf
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# pichenettes/eurorack

> **Micrologiciels et schémas des modules de synthétiseur Eurorack de Mutable Instruments.**

## Le problème
Construire ou modifier un module de synthèse sans son code ni ses plans oblige à tout refaire.

## Ce que ça fait vraiment
Chaque dossier est le micrologiciel d'un module : Braids, Plaits, Rings, Clouds, Marbles et autres.
La structure commune sépare traitement du signal, pilotes matériels, tables générées en Python et chargeur d'amorçage.
Les bibliothèques partagées sont des sous-modules git.

## Comment c'est branché
```mermaid
flowchart TD
  P1["plaits/plaits.cc"] --> P2["plaits/dsp"]
  P1 --> P3["plaits/drivers"]
  P4["plaits/resources"] --> P2
  P5["plaits/bootloader"] --> P1
  GM[".gitmodules"] --> P1
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Il faut du matériel (modules AVR ou STM32) pour exécuter le code. Beads compile sur ordinateur mais n'est pas vérifié sur module.
Le README annonce GPL3 (AVR), MIT (STM32F) et cc-by-sa (matériel), sans licence reconnue par GitHub.

## Ce que ce n'est pas
Pas un synthétiseur logiciel prêt à jouer. La marque Mutable Instruments ne doit pas figurer sur les dérivés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Sans lien avec la data ou l'IA ; intéressant seulement si tu fais du DSP audio embarqué.

