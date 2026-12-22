---
schema: 1
depot: microsoft/dotnet
source_readme_sha: f4d6572adc6eb0f7
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# microsoft/dotnet

> **Page d'entrée** vers les projets et notes de version .NET, pour développeurs .NET.

## Le problème
L'écosystème .NET est réparti sur de nombreux dépôts, difficiles à retrouver.

## Ce que ça fait vraiment
Regroupe les notes de version du .NET Framework, les ruptures de compatibilité et les problèmes connus.
Liste les projets open source (.NET, ASP.NET Core, ML.NET, Roslyn, etc.) et des services gratuits pour l'open source.
Un générateur produit les index.

## Comment c'est branché
```mermaid
flowchart TD
  DR["Documentation/README.md"] --> DC["Documentation/compatibility"]
  DR --> KI["Documentation/KnownIssues"]
  RM["releases/README.md"] --> N48["releases/net48"]
  BC["bc-readme-gen/Program.cs"] --> DC
  PJ["data/platforms.json"] --> LP["listes de projets"]
```

## Essayer
Aucune commande documentée : dépôt purement documentaire.

## Coût et pièges
Gratuit. Les problèmes produit sont à signaler dans les dépôts principaux, pas ici.

## Ce que ce n'est pas
Ni le runtime ni le SDK .NET.
Pas un canal de support officiel.

## Alternatives
Awesome .NET : liste communautaire de bibliothèques, pour chercher un outil précis.

## Pour toi
À ignorer : index documentaire .NET, hors d'un profil data centré sur Python.

