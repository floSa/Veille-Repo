---
schema: 1
depot: CodingWonders/MicroWin
source_readme_sha: 21ed4b00e638d3fc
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

# CodingWonders/MicroWin

> **Outil Windows** qui personnalise une image d'installation Windows, pour administrateurs avertis.

## Le problème
Alléger et préparer une image Windows à la main avec les outils système est long et risqué.

## Ce que ça fait vraiment
Réécriture en C# de MicroWin, issu de WinUtil, avec interface Windows Forms.
`MainForm` pilote des fonctions qui s'appuient sur des outils comme `oscdimg.exe`.
La documentation est publiée avec Hugo.

## Comment c'est branché
```mermaid
flowchart TD
  ps1["Microwin.ps1"] --> main["MainForm.cs"]
  main --> state["AppState.cs"]
  main --> func["functions/"]
  func --> cls["Classes/"]
  func --> tools["tools/oscdimg.exe"]
  hugo["hugo.toml"] --> cont["content/"]
```

## Essayer
```bash
powershell -ExecutionPolicy Bypass -Command "iwr -useb https://raw.githubusercontent.com/CodingWonders/MicroWin/refs/heads/main/Microwin.ps1 | iex"
```

## Coût et pièges
Droits administrateur. La commande exécute un script distant sans vérification.
Binaire non signé ; le README demande de désactiver l'antivirus ou d'ajouter une exclusion.

## Ce que ce n'est pas
Pas un outil pour débutants, l'auteur le dit explicitement.
Pas un outil pour apprendre l'administration système.

## Alternatives
- DISMTools : recommandé par l'auteur pour apprendre la gestion de systèmes.
- WinUtil : projet d'origine de MicroWin.

## Pour toi
Ignorer : personnalisation de Windows sans lien avec la data, et procédure d'installation peu sûre.

