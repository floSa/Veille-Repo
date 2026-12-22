---
schema: 1
depot: AutoDarkMode/Windows-Auto-Night-Mode
source_readme_sha: 41be077efb76284e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# AutoDarkMode/Windows-Auto-Night-Mode

> **Application Windows** qui bascule entre thème clair et sombre selon l'heure ou la luminosité.

## Le problème
Changer à la main le thème de Windows matin et soir est répétitif.
Sinon on garde un écran trop clair la nuit ou trop sombre le jour.

## Ce que ça fait vraiment
Bascule le thème selon le lever et le coucher du soleil ou un capteur de luminosité.
Change aussi fond d'écran, curseur, couleur d'accent, clavier tactile ou fichier .theme.
Peut lancer des scripts personnalisés, et évite de basculer pendant un jeu.
Une interface parle à un service qui applique les changements.

## Comment c'est branché
```mermaid
flowchart TD
  APP["AutoDarkModeApp"] --> COM["AutoDarkModeComms PipeClient.cs"]
  COM --> SVC["AutoDarkModeSvc Service.cs"]
  SVC --> HND["Handlers et Monitors"]
  SVC --> SWC["SwitchComponents"]
  SVC --> LIB["AutoDarkModeLib AdmConfig.cs"]
  APP --> LIB
```

## Essayer
```bash
winget install autodarkmode
```

## Coût et pièges
Gratuit, sans droits administrateur. Windows 10 antérieur à 22H2 non pris en charge.
La mise à jour intégrée ne gère pas les installations pour tous les utilisateurs.

## Ce que ce n'est pas
Pas un thème sombre pour les applications qui n'en ont pas : il change les réglages Windows.
Rien pour Linux ou macOS. Les paquets Chocolatey et Scoop sont non officiels.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour la veille métier : confort de poste Windows, sans lien avec la data ou l'IA.

