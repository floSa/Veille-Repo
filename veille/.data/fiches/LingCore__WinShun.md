---
schema: 1
depot: LingCore/WinShun
source_readme_sha: 8499dc68f038a618
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [télémétrie, mainteneur unique]
verdict: ignorer
---

# LingCore/WinShun

> Recherche de fichiers et lanceur pour Windows : double Ctrl, résultats instantanés, pinyin compris.

## Le problème
La recherche native de Windows est lente et ne trouve pas bien les fichiers chinois ni le contenu des documents.

## Ce que ça fait vraiment
Indexe le NTFS via la table maître (MFT) : millions de fichiers en secondes. Cherche noms, pinyin, contenu (Word, PDF, Excel, code), applications, réglages, historique du presse-papiers. Plugins (traduction, OCR, modèles locaux) et trois skills pour agents (`ws`).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Double Ctrl"] --> B["Boîte de recherche"]
  B --> C["Index MFT / USN"]
  B --> D["Contenu des fichiers"]
  B --> E["Plugins"]
  F["ws (CLI)"] --> C
```

## Essayer
```powershell
winget install LingCore.WinShun
scoop bucket add winshun https://github.com/LingCore/WinShun
scoop install winshun
```
```bash
npx skills add LingCore/WinShun
```

## Coût et pièges
Gratuit. Windows 10/11 64 bits uniquement. Installeur non signé. Statistiques anonymes quotidiennes et vérification de version vers lcstp.com (désactivables). Compilation : Visual Studio 2022, Qt 6.8, CMake. README fourni tronqué.

## Ce que ce n'est pas
Pas multiplateforme ; pas un outil d'indexation de code ou de données. Les plugins de traduction et d'IA peuvent envoyer du texte à un service que tu choisis.

## Alternatives
Everything et Listary, comparés dans la FAQ du README.

## Pour toi
À ignorer : utile à un utilisateur Windows qui cherche beaucoup de fichiers, mais ni data ni MLOps ; Everything couvre déjà le besoin.

