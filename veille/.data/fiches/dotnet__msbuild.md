---
schema: 1
depot: dotnet/msbuild
source_readme_sha: f411134f273b013b
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dotnet/msbuild

> **Moteur de build de .NET**, piloté par des fichiers projet XML, avec ou sans Visual Studio.

## Le problème
Compiler des solutions .NET sur une machine de CI sans IDE nécessite un moteur autonome.

## Ce que ça fait vraiment
Lit des fichiers projet, exécute des tâches livrées ou personnalisées et journalise via des loggers. Une API permet de piloter le moteur par programme.

## Comment c'est branché
```mermaid
flowchart TD
  bs["build.sh / build.cmd"] --> eng["eng/"]
  az["azure-pipelines/"] --> eng
  eng --> tasks["src/Tasks"]
  tasks --> fw["src/Framework"]
  ut["src/Tasks.UnitTests"] --> tasks
```

## Essayer
```bash
git clone https://github.com/dotnet/msbuild
.\build.cmd
```

## Coût et pièges
Gratuit. Compiler le dépôt demande Visual Studio 2026 et .NET Framework 3.5 sous Windows ; la version locale peut échouer pour le C++.

## Ce que ce n'est pas
Pas à compiler pour l'utiliser : ce dépôt sert aux contributeurs. Ce n'est pas un outil de build hors écosystème .NET en pratique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : concerne l'outillage .NET, pas la data ni l'IA.

