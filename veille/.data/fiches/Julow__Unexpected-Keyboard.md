---
schema: 1
depot: Julow/Unexpected-Keyboard
source_readme_sha: 51ec23b34c78adf7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# Julow/Unexpected-Keyboard

> **Clavier Android léger où l'on glisse vers les coins des touches pour plus de caractères.**

## Le problème
Les claviers mobiles rendent pénible la saisie de symboles, surtout pour coder dans Termux.

## Ce que ça fait vraiment
Chaque touche porte des caractères dans ses coins, obtenus par un glissement.
Il gère un historique du presse-papiers et des emojis.
Les dispositions sont générées par des scripts Python puis intégrées à la compilation.
Sans publicité, et annoncé respectueux de la vie privée.

## Comment c'est branché
```mermaid
flowchart TD
  V["Keyboard2View"] --> K2["Keyboard2"]
  K2 --> KEH["KeyEventHandler"]
  KEH --> CK["ComposeKey"]
  KEH --> KD["KeyboardData"]
  GL["gen_layouts.py"] --> KD
  K2 --> CHS["ClipboardHistoryService"]
```

## Essayer
Aucune commande documentée. Disponible sur F-Droid et Google Play.

## Coût et pièges
Gratuit ; le geste vers les coins demande un temps d'adaptation.

## Ce que ce n'est pas
Pas un clavier avec correction intelligente ou modèle de langue annoncés. Il est limité à Android.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Pratique si tu tapes des commandes depuis un téléphone via Termux, mais sans incidence sur ton travail data.

