---
schema: 1
depot: Paving-Base/APK-Installer
source_readme_sha: be59086c1bf41273
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Paving-Base/APK-Installer

> **Installeur d'APK pour Windows**, pour installer des applications Android depuis un PC.

## Le problème
Installer un APK depuis Windows impose des commandes ADB à la main.

## Ce que ça fait vraiment
Analyse le paquet avec AAPTForNet ou AAPT2ForNet.
Lance les commandes ADB et le téléchargement.
Découvre les appareils du réseau par Zeroconf pour l'appairage.

## Comment c'est branché
```mermaid
flowchart TD
  IP["InstallPage.xaml"] --> VM["InstallViewModel.cs"]
  VM --> PK["PackageHelper.cs"]
  VM --> CM["CommandHelper.cs"]
  PK --> AA["AAPTool.cs"]
  PP["PairDevicePage.xaml"] --> ZC["ZeroconfResolver.cs"]
```

## Essayer
Aucune commande : télécharger l'archive, puis clic droit sur `Install.ps1`, « Exécuter avec PowerShell ».

## Coût et pièges
Windows 10 build 17763 minimum, 400 Mo libres. L'installation manuelle ajoute un certificat aux autorités racines de confiance.

## Ce que ce n'est pas
Pas un émulateur Android.
Le README est principalement en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire Android sur PC, hors du champ data et IA.

