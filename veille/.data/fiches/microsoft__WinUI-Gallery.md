---
schema: 1
depot: microsoft/WinUI-Gallery
source_readme_sha: aaff2b126cecfd00
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/WinUI-Gallery

> **Application de démonstration des contrôles WinUI 3**, pour les développeurs d'applications Windows.

## Le problème
Choisir un contrôle Windows sur la seule documentation, sans le voir ni lire son code, ralentit la conception.

## Ce que ça fait vraiment
Chaque page montre un contrôle en action avec son balisage et son code.
Ajoute des pages sur la conception, l'accessibilité et l'interface adaptative.

## Comment c'est branché
```mermaid
flowchart TD
  APP["App.xaml"] --> PG["Pages/"]
  PG --> SM["Samples/"]
  SM --> CT["Controls/ ControlExample"]
  PG --> HP["ControlInfoDataSource"]
  SG["NavigationPageMapperGenerator"] --> PG
  UI["WinUIGallery.UITests"] --> SM
```

## Essayer
```bash
git clone https://github.com/microsoft/WinUI-Gallery.git
```
Puis ouvrir `WinUIGallery.slnx` dans Visual Studio.

## Coût et pièges
Visual Studio 2022 ou plus, avec le composant de développement Windows, et Windows 10 ou plus. En cas d'erreur de compilation, supprimer `nuget.config`.

## Ce que ce n'est pas
Pas la bibliothèque WinUI elle-même ni un gabarit d'application : c'est un catalogue d'exemples.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : développement d'interface Windows, sans rapport avec un profil data ou IA.

