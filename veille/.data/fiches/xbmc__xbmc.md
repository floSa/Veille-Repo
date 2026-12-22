---
schema: 1
depot: xbmc/xbmc
source_readme_sha: f5c290161dcf528d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: ignorer
---

# xbmc/xbmc

> **Lecteur multimédia libre** Kodi pour salon, sur ordinateurs, mobiles et téléviseurs.

## Le problème
Des films, séries et musiques éparpillés sont pénibles à parcourir depuis un canapé.

## Ce que ça fait vraiment
Lit la plupart des formats, localement ou en réseau, et construit une médiathèque avec jaquettes et descriptions.
Listes de lecture, diaporamas, météo, TV en direct (PVR), extensions et habillages.

## Comment c'est branché
```mermaid
flowchart TD
  U["utilisateur"] --> A["Application.cpp"]
  A --> G["GUIWindowManager.cpp"]
  U --> S["InfoScanner.cpp"]
  S --> Sc["scraper.py"]
  S --> D["DatabaseManager.cpp"]
  A --> Ad["AddonManager.cpp"]
  A --> P["PVRManager.cpp"]
```

## Essayer
Aucune commande documentée : télécharger depuis la section téléchargements.

## Coût et pièges
Gratuit. Licence non identifiée par GitHub. La compilation via CMake dépend fortement de la plateforme.

## Ce que ce n'est pas
Pas une source de contenus : il lit les tiens.
Pas un serveur de streaming clé en main.

## Alternatives
non documenté

## Pour toi
À ignorer : logiciel de salon, sans rapport avec un métier data ou MLOps.

