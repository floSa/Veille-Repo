---
schema: 1
depot: MicrosoftDocs/mslearn-interact-with-data-blazor-web-apps
source_readme_sha: f3b0e69b90d0ddac
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# MicrosoftDocs/mslearn-interact-with-data-blazor-web-apps

> **Code d'un module Microsoft Learn** : commande de pizzas avec Blazor Server.

## Le problème
Apprendre à manipuler des données dans une interface Blazor demande un exemple guidé.

## Ce que ça fait vraiment
`Program.cs` lance l'hôte, `App.razor` charge la mise en page et la page Index, qui manipule des classes comme `Pizza` et `Order`.

## Comment c'est branché
```mermaid
flowchart TD
  PROG["Program.cs"] --> HOST["Pages/_Host.cshtml"]
  HOST --> APP["App.razor"]
  APP --> LAY["MainLayout.razor"]
  LAY --> IDX["Pages/Index.razor"]
  IDX --> PIZ["Model/Pizza.cs"]
  IDX --> ORD["Model/Order.cs"]
```

## Essayer
Aucune commande documentée : le README ne contient que des mentions légales.

## Coût et pièges
Gratuit. Contenu sous CC-BY-4.0, code sous MIT selon le README ; SDK .NET nécessaire.

## Ce que ce n'est pas
Ce n'est pas une application de production ni un modèle de projet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf apprentissage de Blazor : aucun apport data ou IA.

