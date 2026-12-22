---
schema: 1
depot: AvaloniaUI/Avalonia
source_readme_sha: 2a66ef8cce6cb3a5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# AvaloniaUI/Avalonia

> **Cadre** d'interface multiplateforme pour .NET, proche de WPF, en XAML.

## Le problème
WPF ne sort pas de Windows, et réécrire une interface pour chaque système est coûteux.

## Ce que ça fait vraiment
Décrit l'interface en XAML avec contrôles, propriétés et un système de styles.
Des backends natifs couvrent Windows, macOS, Linux, iOS, Android et WebAssembly.
Il fournit l'accès aux fichiers par fournisseurs de stockage propres à chaque plateforme.
Des extensions existent pour Visual Studio et VS Code.

## Comment c'est branché
```mermaid
flowchart TD
  X["XAML"] --> C["Controls"]
  C --> T["TopLevel.cs"]
  P["PlatformManager.cs"] --> W["Avalonia.Win32"]
  P --> N["Avalonia.Native"]
  P --> B["Avalonia.Browser"]
  C --> S["Stockage"]
```

## Essayer
```bash
Install-Package Avalonia
Install-Package Avalonia.Desktop
```
Commandes de la console du gestionnaire de paquets NuGet.

## Coût et pièges
Le cadre est sous MIT ; Avalonia XPF, pour porter du WPF, est payant par application et par plateforme.
Nécessite .NET (hors liste). 2 024 issues ouvertes.

## Ce que ce n'est pas
Pas une copie exacte de WPF.
Pas de programme de prime aux bogues de sécurité.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement en environnement .NET ; pour un profil data et IA sous Python, le coût d'entrée n'est pas justifié.

