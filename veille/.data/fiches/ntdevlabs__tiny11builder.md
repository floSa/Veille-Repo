---
schema: 1
depot: ntdevlabs/tiny11builder
source_readme_sha: 4d1ace37adc59a95
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# ntdevlabs/tiny11builder

> **Application Windows** fabriquant un ISO Windows 11 allégé, pour qui choisit les composants.

## Le problème
Windows 11 installe de nombreuses applications et fonctions inutiles sur une VM de test.

## Ce que ça fait vraiment
On choisit une image officielle et ce qu'on garde ; le moteur monte l'image avec DISM, retire des composants et édite le registre hors ligne.
Trois profils : Tiny11, Custom et Core (VM jetables).
Recettes réutilisables ; le média source n'est pas modifié.

## Comment c'est branché
```mermaid
flowchart TD
  U["MainWindow"] --> F["OperationFlow.cs"]
  F --> B["BuildEngine.cs"]
  D["OfficialImageDownloader.cs"] --> B
  B --> P["BuildExecutionPlan.cs"]
  B --> Dm["DismClient.cs"]
  B --> R["OfflineRegistry.cs"]
  X["UnattendBuilder.cs"] --> B
```

## Essayer
Aucune commande : télécharger le ZIP, extraire, ouvrir `Tiny11Builder.exe` en administrateur.

## Coût et pièges
Licence Windows à ta charge. Images 22H2 ou plus. Core désactive Defender et ne peut pas être mis à jour. Aucune licence déclarée.

## Ce que ce n'est pas
Pas une distribution officielle de Microsoft.
Des retraits avancés peuvent casser Windows ; tester en VM.

## Alternatives
non documenté

## Pour toi
À surveiller : utile pour des VM Windows de test légères, pas pour un poste de travail ou de production.

