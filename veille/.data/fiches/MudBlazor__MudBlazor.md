---
schema: 1
depot: MudBlazor/MudBlazor
source_readme_sha: 7e0eb71c1e413677
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# MudBlazor/MudBlazor

> **Composants Material Design pour Blazor**, pour développeurs .NET qui veulent éviter CSS et JavaScript.

## Le problème
Construire une interface Blazor propre demande sinon de réécrire ses composants et de bricoler CSS et JavaScript.

## Ce que ça fait vraiment
Composants écrits en C#, sans dépendance à d'autres bibliothèques de composants, avec JavaScript limité au nécessaire.
Des services internes gèrent par exemple le défilement via l'interopérabilité JS.
Le dépôt inclut une application de documentation et des analyseurs Roslyn avec correctifs.

## Comment c'est branché
```mermaid
flowchart TD
  DEV["Developpeur .NET"] --> COMP["MudBlazor Components"]
  COMP --> SM["ScrollManager.cs"]
  SM --> JS["mudScrollManager.js"]
  COMP --> DOM["DOM navigateur"]
  DEV --> AN["MudBlazor.Analyzers"]
  DOCS["MudBlazor.Docs"] --> COMP
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide d'installation. Exemple d'usage :
```bash
# Dans un fichier .razor
<MudButton Variant="Variant.Filled" Color="Color.Primary">Click Me</MudButton>
```

## Coût et pièges
Gratuit, MIT. Il faut .NET et un projet Blazor.

## Ce que ce n'est pas
Ce n'est pas utilisable hors Blazor.
Le style suit Material Design : s'en écarter demande du CSS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement dans un écosystème .NET, alors que la data passe surtout par Python.

