---
schema: 1
depot: zs1083339604/FaceWinUnlock-Tauri
source_readme_sha: 3347ee8665a35d6e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# zs1083339604/FaceWinUnlock-Tauri

> **Déverrouillage Windows** par reconnaissance faciale avec une webcam ordinaire, pour PC personnels.

## Le problème
Sans caméra infrarouge compatible Windows Hello, on ressaisit son mot de passe à chaque verrouillage.

## Ce que ça fait vraiment
Une interface Vue et Tauri enregistre visages et comptes. Une DLL Credential Provider, injectée dans l'écran de connexion, dialogue par tube nommé. La reconnaissance OpenCV déclenche l'envoi des identifiants, stockés chiffrés en SQLite local, avec détection de vivacité.

## Comment c'est branché
```mermaid
flowchart TD
  A["App.vue"] --> B["stores/faces.js"]
  B --> C["utils/sqlite.js"]
  B --> D["lib.rs"]
  D --> E["faces.rs"]
  D --> F["proc.rs"]
  F --> G["CPipeListener.rs"]
  G --> H["CSampleProvider.rs"]
```

## Essayer
Aucune commande documentée : téléchargement par des liens de partage chinois, puis initialisation dans l'application.

## Coût et pièges
Modifie le registre et Winlogon : une panne peut bloquer l'accès au bureau, et des mots de passe erronés répétés verrouillent le compte. Le code PIN n'est pas pris en charge.

## Ce que ce n'est pas
Pas un équivalent sûr de Windows Hello : la reconnaissance 2D se trompe avec une photo ou une vidéo. Plus open source depuis mars 2026 : le code publié s'arrête à la version 0.3.2, sans le cœur Rust.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : confier son mot de passe Windows à un binaire fermé et contournable est un risque disproportionné.

