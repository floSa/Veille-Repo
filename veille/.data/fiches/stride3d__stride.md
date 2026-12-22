---
schema: 1
depot: stride3d/stride
source_readme_sha: 622aab402f6f4e00
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# stride3d/stride

> **Moteur de jeu en C# avec éditeur visuel, orienté rendu réaliste et réalité virtuelle.**

## Le problème
Développer un jeu ou une application 3D en C# demande un moteur, un éditeur de contenu et une chaîne de rendu.

## Ce que ça fait vraiment
Fournit un moteur modulaire et l'éditeur Game Studio.
Une CLI installe les versions du moteur, crée des projets depuis des modèles et ouvre l'éditeur.
Le rendu gère la réalité virtuelle ; les modèles sont aussi disponibles via `dotnet new`.

## Comment c'est branché
```mermaid
flowchart TD
  user(("Créateur")) --> cli["Stride CLI Program.cs"]
  user --> studio["Game Studio"]
  cli --> versions["SDK manager"]
  studio --> preview["Asset previews"]
  preview --> host["GameEngineHost.cs"]
  profiling["QueryManager.cs"] --> device["GraphicsDevice.cs"]
```

## Essayer
```bash
dotnet tool install -g Stride.Cli
stride sdk install
stride new fps -n MyShooter
cd MyShooter && dotnet run --project MyShooter.Windows
stride studio
```

## Coût et pièges
Gratuit sous MIT, soutenu par la .NET Foundation.
Compiler depuis les sources demande Visual Studio 2026 avec les charges .NET et C++, plus Git LFS.

## Ce que ce n'est pas
Ce README vise surtout les contributeurs ; la prise en main pour faire un jeu est sur le site.
Pas un moteur scripté en Python.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer en data ou MLOps : sauf besoin de simulation 3D en C#, l'écosystème ne croise pas tes outils.

