---
schema: 1
depot: Kethsar/ytarchive
source_readme_sha: a4781256a8b11b3e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Kethsar/ytarchive

> **Outil en ligne de commande** qui enregistre un direct YouTube depuis son début.

## Le problème
Un direct déjà commencé, ou supprimé ensuite, se perd si on ne l'enregistre pas depuis le début.

## Ce que ça fait vraiment
Il télécharge les fragments audio et vidéo, peut attendre un direct programmé ou surveiller une chaîne, reprendre un téléchargement, puis assembler avec FFmpeg.

## Comment c'est branché
```mermaid
flowchart TD
  C["netscape_cookies.go"] --> M["main.go"]
  M --> Y["ytcfg.go"]
  M --> P["player_response.go"]
  P --> I["Info.go"]
  M --> U["yt_ump.go"]
  M --> F["FFmpeg"]
```

## Essayer
```bash
go install github.com/Kethsar/ytarchive@dev
ytarchive -w https://www.youtube.com/watch?v=CnWDmKx9cQQ 1080p60/best
```

## Coût et pièges
FFmpeg requis, et `--potoken` est presque obligatoire avec des cookies.
Trop de threads provoque des erreurs 401, et la surveillance remplit le disque.

## Ce que ce n'est pas
Ce n'est pas un téléchargeur de vidéos classiques (VOD).
L'usage doit respecter les droits et les conditions de YouTube.

## Alternatives
- yt-dlp : recommandé par l'auteur pour les VOD, activement maintenu.

## Pour toi
À ignorer au profit de yt-dlp, parce que l'entretien est à l'arrêt depuis un an et le jeton PO rend l'usage fragile.

