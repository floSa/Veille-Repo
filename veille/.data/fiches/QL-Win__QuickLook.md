---
schema: 1
depot: QL-Win/QuickLook
source_readme_sha: 18e99edfd1896b4d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# QL-Win/QuickLook

> **Aperçu instantané** des fichiers sous Windows avec la barre d'espace, pour tous.

## Le problème
Ouvrir une application juste pour regarder un fichier fait perdre du temps.

## Ce que ça fait vraiment
Affiche images, vidéos, PDF, Office, Markdown, code, archives et binaires.
Une application WPF résidente choisit un plugin de visualisation selon le fichier.
S'intègre à l'Explorateur et accepte des plugins `.qlplugin`.

## Comment c'est branché
```mermaid
flowchart TD
  A["App.xaml"] --> F["FocusMonitor.cs"]
  F --> W["ViewWindowManager"]
  W --> P["PluginManager.cs"]
  P --> I["IViewer.cs"]
  W --> V["ViewerWindow.xaml"]
  H["DialogHook.cpp"] --> A
```

## Essayer
```powershell
scoop bucket add extras
scoop install quicklook
```

## Coût et pièges
Gratuit. La version Microsoft Store ne prend pas bien en charge les boîtes de dialogue Ouvrir et Enregistrer.
Les plugins sont du code tiers à installer avec prudence.

## Ce que ce n'est pas
Pas un éditeur, et Windows uniquement.
Les durées annoncées dans le README ne sont pas un banc mesuré.

## Alternatives
Aucune alternative nommée hors le Quick Look de macOS.

## Pour toi
À surveiller : confort de poste pour survoler des fichiers, sans effet sur tes pipelines.

