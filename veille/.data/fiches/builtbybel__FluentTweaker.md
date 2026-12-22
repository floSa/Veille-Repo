---
schema: 1
depot: builtbybel/FluentTweaker
source_readme_sha: 7d70ef5f994282ee
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# builtbybel/FluentTweaker

> Utilitaire WinUI 3 pour ajuster Windows réglage par réglage, avec retour arrière.

## Le problème
Les réglages utiles de Windows sont dispersés et obscurs.
Les outils de réglage habituels appliquent des dizaines de changements d'un coup.

## Ce que ça fait vraiment
Regroupe des réglages d'interface, de confidentialité, d'IA, d'explorateur et de performances.
Chaque réglage est consultable avant application et annulable.
Les pages déclenchent les réglages définis dans Features, alimentés par des fichiers ini et des scripts PowerShell.
C'est l'aboutissement de la lignée Winslop puis Winslopr.

## Comment c'est branché
```mermaid
flowchart TD
  VIEWS["Views"] --> FEAT["Features"]
  INI["Wintweak2.ini"] --> FEAT
  PLUG["plugins ps1"] --> FEAT
  STORE["store"] --> PLUG
  FEAT --> HELP["Helpers"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, Windows uniquement. Aucune licence déclarée.
Les fiches du catalogue pour ce dépôt et Winslopr portent les mêmes chiffres et le même README : doublon probable.

## Ce que ce n'est pas
Pas un optimiseur miracle ni un nettoyeur de fichiers.
La réversibilité annoncée ne dispense pas d'un point de restauration.

## Alternatives
FluentCleaner, du même auteur, pour le nettoyage de fichiers.

## Pour toi
À ignorer : outil de poste de travail sans rapport avec la data ou l'IA.

