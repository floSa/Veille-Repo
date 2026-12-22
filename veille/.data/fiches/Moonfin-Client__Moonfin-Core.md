---
schema: 1
depot: Moonfin-Client/Moonfin-Core
source_readme_sha: 39da4b962216568b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Moonfin-Client/Moonfin-Core

> **Client multimédia** Flutter pour serveurs Jellyfin, Emby, Plex et Silo sur tous écrans.

## Le problème
Les clients officiels diffèrent d'un appareil à l'autre et se personnalisent peu.

## Ce que ça fait vraiment
Un code commun couvre mobile, bureau, TV et web : lecture HDR et Dolby Vision, téléchargements hors ligne, livres et rétro-jeux.
Il fusionne plusieurs serveurs en une bibliothèque.
Certaines fonctions (recherche en phrase, calendrier, notifications) passent par le greffon serveur Moonbase.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> ui["lib/ui/"]
  ui --> data["lib/data/"]
  ui --> play["lib/playback/"]
  data --> core["server_core/"]
  emby["server_emby/"] --> core
  silo["server_silo/"] --> core
  play --> vid["moonfin_native_video/"]
```

## Essayer
```bash
git clone https://github.com/Moonfin-Client/Moonfin-Core.git
cd Moonfin-Core
flutter pub get
```

## Coût et pièges
Il faut un serveur multimédia existant. Compiler demande Flutter 3.47 et la chaîne de chaque cible.
Avec Silo, plusieurs fonctions sont masquées ou absentes.

## Ce que ce n'est pas
Ce n'est pas un serveur multimédia et il ne fournit aucun contenu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : loisir domestique, sans lien avec la data ou l'IA.

