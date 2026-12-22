---
schema: 1
depot: sameerasw/essentials
source_readme_sha: 657a93de43390007
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# sameerasw/essentials

> Boîte à outils Android de réglages et contournements de confort, surtout pour les téléphones Pixel.

## Le problème
Android et les Pixel laissent des manques d'ergonomie et de personnalisation. Il faut sinon empiler plusieurs petites applications.

## Ce que ça fait vraiment
L'application propose tuiles de réglages rapides, widgets, remappage de boutons et automatisations à déclencheurs. S'y ajoutent une surcouche « Island », un clavier avec suggestions et un filigrane d'images. Les commandes avancées passent par Shizuku ou le root. Une version Wear OS est mentionnée.

## Comment c'est branché
```mermaid
flowchart TD
  U["Feature screens"] --> S["SettingsRepository.kt"]
  A["Accessibility service"] --> H["System handlers"]
  H -.-> SH["Shizuku ou root"]
  E["AutomationEditorActivity.kt"] --> D["DIY automation model"]
  AS["AutomationService.kt"] --> AM["AutomationManager.kt"]
  AM --> X["Action executors"]
```

## Essayer
Aucune commande d'installation : on installe un APK. Seule la validation des traductions est documentée.
```bash
python3 scripts/validate_strings.py
python3 scripts/validate_strings.py --fix
```

## Coût et pièges
Installation hors Play Store : il faut désactiver Play Protect, voire la protection avancée. Les permissions d'accessibilité et de notifications sont sensibles.

## Ce que ce n'est pas
Ce n'est pas un module root autonome. Le README détaille peu chaque fonction, et l'architecture n'a été échantillonnée qu'en partie.

## Alternatives
- rushiranpise/Shizuku-Next : fournisseur de commandes à associer, pas un remplaçant.

## Pour toi
À ignorer : personnalisation de téléphone, et l'installation demande d'abaisser des protections Android pour un bénéfice sans rapport avec votre métier.

