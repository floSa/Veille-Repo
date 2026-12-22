---
schema: 1
depot: microsoft/Windows-driver-samples
source_readme_sha: ac5b15fa7b4f5bcf
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/Windows-driver-samples

> **Exemples officiels de pilotes Windows 11 pour les développeurs utilisant le WDK.**

## Le problème
Écrire un pilote Windows sans exemple de référence est long et source d'erreurs.

## Ce que ça fait vraiment
Rassemble des exemples par famille de matériel : réseau, audio, USB, stockage, capteurs.
Chaque dossier contient des solutions Visual Studio autonomes.
Des scripts PowerShell et des fichiers MSBuild compilent l'ensemble avec une liste d'exclusions.

## Comment c'est branché
```mermaid
flowchart TD
  A["Build-Samples.ps1"] --> B["Directory.Build.props"]
  A --> C["exclusions.csv"]
  B --> D["network/wlan"]
  B --> G["audio/sysvad"]
  B --> J["filesys/miniFilter"]
  G --> H["avstream/avscamera"]
```

## Essayer
Aucune commande documentée dans le README : on ouvre les solutions avec Visual Studio 2022 et le WDK.

## Coût et pièges
Gratuit sous MS-PL ; il faut Windows, Visual Studio 2022 et le Windows Driver Kit.
Les exemples demandent des modifications avant toute mise en production.

## Ce que ce n'est pas
Pas des pilotes prêts à installer : c'est du code d'apprentissage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : développement noyau Windows, très loin d'un travail data ou MLOps.

