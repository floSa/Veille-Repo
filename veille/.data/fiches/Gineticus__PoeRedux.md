---
schema: 1
depot: Gineticus/PoeRedux
source_readme_sha: e2d908aec8a570f3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Gineticus/PoeRedux

> **Application Windows** qui patche l'affichage de Path of Exile 1 et 2.

## Le problème
Le jeu limite le zoom et affiche brouillard, particules et ombres qu'on ne peut pas couper.
Le modifier à la main dans les fichiers est risqué.

## Ce que ça fait vraiment
Applique des patchs : zoom, minicarte révélée, barres de vie, effets désactivés.
Sauvegarde les octets d'origine avant chaque écriture et permet de restaurer.
L'interface Avalonia déclenche un moteur de patchs qui lit l'index du jeu.

## Comment c'est branché
```mermaid
flowchart TD
  MV["MainWindow.axaml"] --> VM["MainWindowViewModel.cs"]
  VM --> PR["PatchRunner.cs"]
  PR --> BM["BackupManager.cs"]
  PR --> GI["GameIndex.cs"]
  PR --> PC["PatchCatalog.cs"]
  PT["PatchTests.cs"] --> PR
```

## Essayer
Aucune commande documentée : télécharger `PoeRedux-win-x64.exe` depuis les Releases et le lancer.

## Coût et pièges
Windows 10 (2004) ou plus. Modifie des fichiers du jeu : risque de sanction du compte, non abordé par le README.
La vérification des fichiers annule les patchs.

## Ce que ce n'est pas
Pas un outil officiel du studio.
Pas sans effet sur l'équité : minicarte révélée et barres de vie donnent un avantage.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : modificateur de jeu sans lien avec ton métier, avec un risque pour le compte.

