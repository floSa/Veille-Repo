---
schema: 1
depot: Parcoil/Sparkle
source_readme_sha: a169dbe6e1728f7a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# Parcoil/Sparkle

> **Outil d'optimisation Windows** avec réglages réversibles, pour qui veut alléger son PC.

## Le problème
Windows arrive avec des applications, services et télémétrie superflus.

## Ce que ça fait vraiment
Applique 40 réglages réversibles par scripts PowerShell.
Nettoie fichiers temporaires et caches, change le DNS, installe des applications en lot.
Crée des points de restauration et affiche l'état du système.

## Comment c'est branché
```mermaid
flowchart TD
  H["pages/Tweaks.tsx"] --> F["preload/index.ts"]
  F --> A["main/index.ts"]
  A --> B["tweakHandler.ts"]
  B --> C["powershell.ts"]
  C --> J["apply.ps1"]
  C --> K["unapply.ps1"]
```

## Essayer
```powershell
irm https://getsparkle.net/get | iex
```

## Coût et pièges
Droits administrateur requis, version bêta, exécutable non signé. La commande exécute un script distant sans relecture : sauvegarder avant.

## Ce que ce n'est pas
Pas de gain de performance garanti : cela dépend du matériel.
Pas de CI/CD à ce jour.

## Alternatives
CTT WinUtil : alternative PowerShell plus légère, sans Electron.

## Pour toi
À ignorer : modifier le système avec un script distant en droits administrateur est trop risqué pour un poste de travail.

