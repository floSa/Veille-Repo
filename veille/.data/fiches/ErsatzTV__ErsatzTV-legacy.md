---
schema: 1
depot: ErsatzTV/ErsatzTV-legacy
source_readme_sha: ccb10688f399e084
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ErsatzTV/ErsatzTV-legacy

> **Arborescence jumelle d'ErsatzTV**, serveur de chaînes TV personnelles à partir d'une médiathèque.

## Le problème
Recréer une diffusion continue et programmée à partir de ses propres fichiers.

## Ce que ça fait vraiment
Même serveur que ErsatzTV : chaînes programmées, IPTV et EPG.
Intégration Plex, Jellyfin, Emby ; musique et sous-titres.
Pages Blazor, couches Application et Core, SQLite ou MySQL, flux via FFmpeg.
Le README est identique à celui du dépôt principal.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["ErsatzTV/Pages/"] --> APPL["Application/Playouts"]
  SRV["ErsatzTV/Services/"] --> APPL
  APPL --> CORE["Core/Domain"]
  APPL --> DATA["Infrastructure/Data"]
  APPL --> JF["Infrastructure/Jellyfin"]
  APPL --> SCH["Core/Scheduling"]
  SCH --> FF["ErsatzTV.FFmpeg/Decoder"]
```

## Essayer
```bash
# Aucune commande documentée dans le README : voir ersatztv.org.
```

## Coût et pièges
Gratuit, licence Zlib, avec ses propres médias et un serveur.
Le nom « legacy » invite à vérifier quel dépôt est maintenu ; le README ne le précise pas.

## Ce que ce n'est pas
Pas un produit distinct : c'est le doublon d'ErsatzTV.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : doublon d'un outil de loisir, sans intérêt pour un profil data.

