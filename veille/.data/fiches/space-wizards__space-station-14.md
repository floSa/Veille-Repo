---
schema: 1
depot: space-wizards/space-station-14
source_readme_sha: bef20443fcf421b4
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# space-wizards/space-station-14

> Jeu multijoueur, remake de Space Station 13, avec son contenu et son moteur en C#.

## Le problème
Héberger ou créer du contenu pour ce jeu demande le code complet. Les joueurs, eux, passent par Steam ou le téléchargement autonome.

## Ce que ça fait vraiment
Le client et le serveur chargent le paquet de contenu de ce dépôt sur le moteur Robust Toolbox. Il couvre des systèmes de jeu comme stockage, atmosphère, cargo, chimie et accès. La logique partagée permet au client de prédire les actions.

## Comment c'est branché
```mermaid
flowchart TD
  C["Content.Client/Program.cs"] --> UI["StorageUIController.cs"]
  UI --> SH["SharedStorageSystem.cs"]
  SH --> ST["StorageComponent.cs"]
  CMD["StorageCommand.cs"] --> SH
  V["StorageVoiceControlSystem.cs"] --> SH
```

## Essayer
```bash
git clone https://github.com/space-wizards/space-station-14.git
cd space-station-14
python RUN_THIS.py
dotnet build
```

## Coût et pièges
SDK .NET et Python nécessaires, avec sous-modules à initialiser. Les contributions générées par IA sont refusées.

## Ce que ce n'est pas
Ce n'est pas un moteur généraliste. Le volume d'issues ouvertes (plus de 4 000) reflète la taille du chantier.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : un jeu, qui refuse en plus les contributions assistées par IA, sans rapport avec votre métier.

