---
schema: 1
depot: EllyVR/VRCVideoCacher
source_readme_sha: 6f06e7a47d51b921
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dépend d'un SaaS]
verdict: ignorer
---

# EllyVR/VRCVideoCacher

> **Application qui fiabilise et met en cache les vidéos YouTube dans VRChat et Resonite.**

## Le problème
Les changements de diffusion de YouTube font échouer la lecture des vidéos dans ces mondes virtuels.

## Ce que ça fait vraiment
Remplace le `yt-dlp.exe` du jeu par un relais vers l'application, qui récupère ou rediffuse la vidéo et la garde en cache disque. Elle s'appuie sur les cookies YouTube de l'utilisateur, offre un tableau de bord et se met à jour seule. Windows et Linux.

## Comment c'est branché
```mermaid
flowchart TD
  STUB["yt-dlp.exe stub"] --> PROG["Program.cs"]
  PROG --> DL["VideoDownloader.cs"]
  DL --> CACHE["CacheManager.cs"]
  UI["Views et ViewModels"] --> CACHE
  APP["App.axaml"] --> UI
  CACHE --> STUB
```

## Essayer
Aucune commande documentée dans le README, hors option `--nogui` mentionnée pour le mode sans interface.

## Coût et pièges
Fournir ses cookies YouTube expose le compte : le README conseille un compte secondaire. Sans Premium, les publicités causent un délai au démarrage.

## Ce que ce n'est pas
Ce n'est pas un téléchargeur généraliste. L'accès automatisé à YouTube reste soumis à ses règles et peut casser à tout changement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un outil de confort pour la réalité virtuelle, sans licence et manipulant des cookies de compte.

