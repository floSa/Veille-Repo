---
schema: 1
depot: KnifeLemon/Filee
source_readme_sha: a237ff5b2d13fe1d
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# KnifeLemon/Filee

> Convertisseur de fichiers local, déclenché par glisser-déposer sur un menu circulaire près du curseur.

## Le problème
Convertir un fichier oblige à ouvrir un site en ligne (avec envoi des données) ou une suite bureautique.

## Ce que ça fait vraiment
On maintient une touche, on glisse des fichiers et on les dépose sur un format. Environ 270 formats : images, PDF, Word, Excel, HWP, e-books, archives, polices, CAD, 3D, géospatial. La plupart marchent sans Office ; certains demandent un moteur optionnel (Ghostscript, LibreOffice, Pandoc, calibre, FFmpeg) téléchargé à la demande. Commande `filee`, dossiers surveillés, presets. Rien n'est envoyé en ligne.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  DRAG["Glisser des fichiers"] --> DONUT["Menu circulaire"]
  DONUT --> CORE["Convertisseurs intégrés"]
  CORE --> ENG["Moteurs optionnels"]
  CORE --> OUT["Fichier à côté de l'original"]
  CLI["Commande filee"] --> CORE
```

## Essayer
```powershell
winget install KnifeLemon.Filee
```
```bash
filee convert photo.heic --to jpg
filee convert *.png --to webp --quality 80 -o converted
filee watch D:\Inbox --to pdf --move-originals
```

## Coût et pièges
Gratuit. Sur Linux, les gestes de glisser demandent X11. Le paquet macOS n'est pas notarisé. Connexions réseau limitées : vérification des mises à jour, moteurs, galerie de presets. Compilation avec .NET 10 si besoin.

## Ce que ce n'est pas
Ni un service en ligne ni un éditeur : il convertit, sans modifier le contenu. Le bouton Signer PDF pose une image de signature, pas une signature numérique à certificat.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique pour convertir des formats variés sans envoyer de données ; sans lien direct avec ton travail IA, donc à garder pour le confort.

