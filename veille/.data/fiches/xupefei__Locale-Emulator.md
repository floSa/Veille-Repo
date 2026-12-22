---
schema: 1
depot: xupefei/Locale-Emulator
source_readme_sha: 53464419beb767c7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [archivé, dernier commit ancien, licence copyleft]
verdict: ignorer
---

# xupefei/Locale-Emulator

> **Lanceur Windows** qui fait croire à une application qu'elle tourne dans une autre région.

## Le problème
Certains logiciels, souvent japonais ou chinois, affichent du texte illisible ou refusent de démarrer sur un Windows réglé autrement.
Changer la langue système entière pour un seul programme est pénible.

## Ce que ça fait vraiment
Il lance un programme donné avec une langue et une région système simulées, profil par profil.
On passe par une interface WPF ou par le menu contextuel de l'explorateur.
Le lancement redirige notamment le registre pour l'application visée.
Le cœur natif vit dans un dépôt séparé, Locale-Emulator-Core.

## Comment c'est branché
```mermaid
flowchart TD
  gui["LEGUI/App.xaml.cs"] --> prof["LECommonLibrary/LEProfile.cs"]
  ctx["LEContextMenuHandler/FileContextMenuExt.cs"] --> prof
  prof --> cfg["LECommonLibrary/LEConfig.cs"]
  ctx --> proc["LEProc/Program.cs"]
  proc --> ldr["LEProc/LoaderWrapper.cs"]
  proc --> reg["LEProc/LERegistryRedirector.cs"]
```

## Essayer
Aucune commande documentée. La compilation passe par Visual Studio 2015 ou 2017, en ouvrant `LocaleEmulator.sln`, puis en copiant les DLL du dépôt Core.

## Coût et pièges
Windows uniquement. Le dépôt est archivé et n'a plus reçu de code depuis 2022 ; 212 issues restent ouvertes.
Compiler demande aussi de construire le dépôt Core à part.

## Ce que ce n'est pas
Ce n'est pas un traducteur d'interface ni une machine virtuelle.
Ce n'est pas un projet maintenu : aucun correctif à attendre pour les versions récentes de Windows.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utilitaire de bureau Windows archivé, sans lien avec la data, l'IA ou le MLOps.

