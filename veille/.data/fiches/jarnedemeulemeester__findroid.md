---
schema: 1
depot: jarnedemeulemeester/findroid
source_readme_sha: af2f0982e89075b1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# jarnedemeulemeester/findroid

> **Client Android natif pour Jellyfin**, pour regarder films et séries de son serveur.

## Le problème
L'auteur veut une interface native pour parcourir et lire sa médiathèque Jellyfin sur mobile.

## Ce que ça fait vraiment
Parcourt et lit films et séries en lecture directe, sans transcodage.
Permet le téléchargement pour lecture hors ligne.
Utilise ExoPlayer ou mpv, avec image dans l'image et saut de segments.

## Comment c'est branché
```mermaid
flowchart TD
  PH["app/phone"] --> FILM["modes/film"]
  TV["app/tv"] --> FILM
  FILM --> CORE["core/src"]
  FILM --> PL["player/core"]
  PL --> PLL["player/local"]
  CORE --> DATA["data/src"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Exige un serveur Jellyfin 12.0 ou plus. Projet à un stade précoce, des bogues sont attendus ; 313 issues ouvertes.

## Ce que ce n'est pas
Pas un serveur multimédia, pas de transcodage.
Android TV est annoncé comme fonction prévue.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application de loisir pour médiathèque personnelle.

