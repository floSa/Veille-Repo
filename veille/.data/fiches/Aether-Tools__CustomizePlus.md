---
schema: 1
depot: Aether-Tools/CustomizePlus
source_readme_sha: fd6de23a5589318a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Aether-Tools/CustomizePlus

> **Plugin Dalamud** modifiant les os des personnages de Final Fantasy XIV en jeu.

## Le problème
Le créateur de personnage du jeu limite les proportions réglables.

## Ce que ça fait vraiment
Applique des manipulations d'os pendant la partie.
Organise le tout en profils, modèles et armatures, avec une fenêtre d'édition.
Communique avec d'autres plugins par IPC, dont Penumbra.

## Comment c'est branché
```mermaid
flowchart TD
A1["CustomizePlus.cs"] --> A2["ServiceManagerBuilder.cs"]
A2 --> P["ProfileManager.cs"]
P --> T["TemplateManager.cs"]
P --> AR["ArmatureManager.cs"]
UI["MainWindow.cs"] --> P
API["CustomizePlusIpc.cs"] --> P
```

## Essayer
Aucune commande : ajouter un dépôt Dalamud Aether Tools ou Sea of Stars, puis installer depuis le gestionnaire.

## Coût et pièges
Il faut le jeu et Dalamud ; les plugins tiers peuvent enfreindre les conditions de l'éditeur.
Ne pas utiliser le `repo.json` de ce dépôt.

## Ce que ce n'est pas
Pas affilié à Square Enix.
Le support passe par Discord, pas par les issues.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un plugin cosmétique de jeu.

