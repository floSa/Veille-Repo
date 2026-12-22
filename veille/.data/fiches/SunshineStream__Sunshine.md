---
schema: 1
depot: SunshineStream/Sunshine
source_readme_sha: 93281ca50718d30a
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# SunshineStream/Sunshine

> **Serveur auto-hébergé** de streaming de jeux pour les clients Moonlight, avec encodage matériel.

## Le problème
Jouer à distance sur la machine puissante de la maison sans dépendre d'un service de cloud gaming.

## Ce que ça fait vraiment
Capture l'écran, encode la vidéo (AMD, Intel, Nvidia ou logiciel) et diffuse vers Moonlight.
Relaie les entrées, dont plusieurs manettes émulées.
Une interface web gère la configuration et l'appairage.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.cpp"] --> NV["src/nvhttp.cpp"]
  M --> CF["src/confighttp.cpp"]
  NV --> R["src/rtsp.cpp"]
  R --> S["src/stream.cpp"]
  S --> V["src/video.cpp"]
  S --> I["src/input.cpp"]
  V --> ENC["src/nvenc"]
```

## Essayer
Aucune commande documentée dans le README : les téléchargements et la documentation sont sur le site du projet.

## Coût et pièges
Un GPU compatible et un bon réseau (Ethernet ou Wi-Fi 5 GHz) sont nécessaires. Certaines manettes exigent un pilote virtuel installé et licencié séparément.

## Ce que ce n'est pas
Ce n'est pas le client : il faut Moonlight en face. La prise en charge varie selon le système et la capture, et les tableaux matériels sont en cours.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : un outil de jeu à distance, hors du champ data et MLOps.

