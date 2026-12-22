---
schema: 1
depot: waveshareteam/e-Paper
source_readme_sha: 33b7549a404fcde9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# waveshareteam/e-Paper

> **Pilotes et exemples** pour les écrans à encre électronique Waveshare sur Raspberry Pi, Arduino et STM32.

## Le problème
Chaque modèle d'écran a son protocole et sa séquence d'initialisation.
Partir de zéro depuis la fiche technique est lent.

## Ce que ça fait vraiment
Il fournit du code C et Python pour Raspberry Pi et Jetson Nano, des exemples Arduino (UNO R3 et R4) et STM32.
Les nouveaux écrans ont chacun leur dossier autonome dans `E-paper_Separate_Program`.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> S["E-paper_Separate_Program"]
  R --> C["RaspberryPi_JetsonNano/c"]
  C --> P["RaspberryPi_JetsonNano/python"]
  R --> A["Arduino"]
  R --> T["STM32F103ZET6"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au site Waveshare.

## Coût et pièges
Il faut acheter un écran et une carte compatibles.
Aucune licence déclarée, et les derniers écrans n'ont pas d'exemple Arduino UNO R3.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque unifiée : le code est réparti par carte et par écran.
La documentation du README est très mince.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer sauf si tu bricoles un tableau de bord sur encre électronique avec ce matériel, car l'intérêt se limite à ces écrans.

