---
schema: 1
depot: sabrogden/Ditto
source_readme_sha: 1a1c326bd3e9ef06
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# sabrogden/Ditto

> Gestionnaire d'historique du presse-papiers pour Windows, pour qui recopie souvent du texte ou des images.

## Le problème
Le presse-papiers Windows ne garde que le dernier élément copié : le précédent est perdu.

## Ce que ça fait vraiment
Enregistre chaque copie (texte, images, HTML, formats personnalisés) dans une base SQLite locale. Une icône de zone de notification ou le raccourci Ctrl+` ouvre l'historique, on valide un élément pour le coller dans la fenêtre précédente. Le code montre des add-ins DLL, des scripts ChaiScript à la copie, un chiffrement optionnel et un transfert entre postes.

## Comment c'est branché
```mermaid
flowchart TD
  APP["CP_Main.cpp"] --> V["ClipboardViewer.cpp"]
  V --> CT["CopyThread.cpp"]
  CT --> CL["Clip.cpp"]
  CL --> DB["DatabaseUtilities.cpp SQLite"]
  QP["QPasteWnd.cpp"] --> DB
  QP --> PP["ProcessPaste.cpp"]
```

## Essayer
```bash
choco install ditto
winget install -e --id Ditto.Ditto
```

## Coût et pièges
Gratuit. Windows uniquement ; installeur, version portable, Chocolatey, winget ou Windows Store. Le README affirme : pas de connexion, pas de cloud, pas de télémétrie.

## Ce que ce n'est pas
Pas multiplateforme, pas de synchronisation cloud. Le dépôt a beaucoup d'issues ouvertes (797) pour un seul mainteneur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : un confort Windows sans lien avec ton travail data/IA, sauf si tu es sous Windows et colles beaucoup de snippets.

