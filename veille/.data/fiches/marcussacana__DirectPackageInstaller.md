---
schema: 1
depot: marcussacana/DirectPackageInstaller
source_readme_sha: dca2dd9d505f4012
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# marcussacana/DirectPackageInstaller

> Application qui prévisualise et envoie des paquets PKG à une PS4 ou PS5 modifiée.

## Le problème
Installer un paquet sur console demande de le télécharger puis de le transférer, lentement.

## Ce que ça fait vraiment
Envoie un PKG par lien direct via Remote Package Installer, GoldHEN ou etaHEN.
Sert de proxy, télécharge en segments et gère les archives RAR ou 7z et les sources NFS.
Une CLI expérimentale existe.

## Comment c'est branché
```mermaid
flowchart TD
  DESK["Desktop"] --> CORE["DirectPackageInstaller"]
  AND["Android"] --> CORE
  WEB["Web"] --> CORE
  CORE --> PAY["Payload/main.c"]
  PAY --> LIBJ["ps4-libjbc"]
  BUILD["Build.cmd"] --> CORE
```

## Essayer
```bash
./DirectPackageInstaller.Desktop -help
dotnet DirectPackageInstaller.Desktop.dll
```

## Coût et pièges
Runtime .NET 8 requis hors macOS, console déjà modifiée, espace disque égal au PKG. Le piratage engage ta responsabilité.

## Ce que ce n'est pas
Ce n'est pas un outil de déblocage de console. La CLI ne gère ni les archives ni le mode segmenté.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire pour consoles modifiées, sans rapport avec la data ou l'IA.

