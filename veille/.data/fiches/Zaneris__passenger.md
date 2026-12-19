---
schema: 1
depot: Zaneris/passenger
source_readme_sha: 08320b01b7c06ddd
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Zaneris/passenger

> IDE gratuit pour C# et .NET avec débogage à rebours, profilage et Hot Reload intégrés.

## Le problème
Débogueur avancé, profileur et outils de base de données sont d'ordinaire dans des IDE payants ou des extensions.

## Ce que ça fait vraiment
IDE construit sur .NET 11 : débogueur qui enregistre chaque appel (retour en arrière), Hot Reload, profilage CPU et mémoire, DB Deck pour de nombreuses bases, débogage de conteneurs et d'Aspire, prise en charge de Godot 4, concepteurs XAML. Un agent (Claude Code, Codex, Copilot) peut le piloter en MCP.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Éditeur C# (Roslyn)"] --> B["Débogueur (ICorDebug)"]
  A --> C["Profileur (EventPipe)"]
  A --> D["DB Deck"]
  A --> E["Serveur MCP --mcp-attach"]
  E --> F["Agent de code"]
```

## Essayer
```bash
brew install passenger-ide
winget install PassengerIDE.Passenger
passenger-ide . --file Program.cs --caret 12:5
```

## Coût et pièges
Gratuit, MIT, sans télémétrie annoncée. Un SDK .NET 8+ est requis pour tes projets, Git aussi, Node pour le web. Dépôt créé en octobre 2026 avec 168 issues ouvertes. Traductions faites par machine. README fourni tronqué.

## Ce que ce n'est pas
Ni .NET Framework ni Mono. Le concepteur Windows Forms ne fonctionne que sous Windows.

## Alternatives
Visual Studio et Rider sont évoqués dans le README (raccourcis, outils payants).

## Pour toi
À ignorer : un IDE .NET ne sert pas ton quotidien data/IA, sauf si tu écris du C# ; sa jeunesse appelle à la prudence.

