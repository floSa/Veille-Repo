---
schema: 1
depot: ErsatzTV/ErsatzTV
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

# ErsatzTV/ErsatzTV

> **Serveur auto-hébergé** qui transforme une médiathèque en chaînes TV avec guide des programmes.

## Le problème
Une médiathèque à la demande oblige à choisir sans cesse ; on perd le zapping de la télévision.

## Ce que ça fait vraiment
Crée et programme des chaînes, diffusées en IPTV avec EPG.
Se connecte à Plex, Jellyfin ou Emby.
Transcodage matériel NVENC, QSV, VAAPI, AMF ou VideoToolbox.
Interface Blazor, base SQLite ou MySQL, flux produits via FFmpeg.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["ErsatzTV/Pages/"] --> APPL["ErsatzTV.Application"]
  SCAN["ErsatzTV.Scanner"] --> APPL
  APPL --> CORE["ErsatzTV.Core/Domain"]
  APPL --> DATA["Infrastructure/Data"]
  APPL --> PLEX["Infrastructure/Plex"]
  APPL --> SCH["Core/Scheduling"]
  SCH --> FF["ErsatzTV.FFmpeg"]
```

## Essayer
```bash
# Aucune commande documentée dans le README : voir ersatztv.org.
```

## Coût et pièges
Gratuit, licence Zlib. Il faut ses propres médias et un serveur ; un GPU aide au transcodage sans être obligatoire.

## Ce que ce n'est pas
Pas un fournisseur de contenus ni de chaînes réelles.
Pas un remplaçant de Plex ou Jellyfin, qu'il complète.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un loisir de homelab, sans lien avec la data ou l'IA.

