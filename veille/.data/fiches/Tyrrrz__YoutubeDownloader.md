---
schema: 1
depot: Tyrrrz/YoutubeDownloader
source_readme_sha: 83e69f01b953c09c
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Tyrrrz/YoutubeDownloader

> Application de bureau pour télécharger vidéos, playlists et chaînes YouTube, pour utilisateurs finaux.

## Le problème
Récupérer une vidéo ou une playlist YouTube dans le format voulu demande des outils en ligne de commande ou douteux.

## Ce que ça fait vraiment
Interface graphique multiplateforme (Avalonia) : coller une URL, une playlist, une chaîne ou une recherche, choisir qualité et format. Intègre les pistes audio alternatives, les sous-titres et les métadonnées (via MusicBrainz). Connexion possible à un compte pour le contenu privé. S'appuie sur YoutubeExplode et FFmpeg.

## Comment c'est branché
```mermaid
flowchart TD
  UI["YoutubeDownloader : vues et view-models"] --> SV["Services"]
  UI --> CR["YoutubeDownloader.Core"]
  CR --> RS["Resolving"]
  RS --> DL["Downloading"]
  DL --> TG["Tagging"]
  DL --> FF["FFmpeg.cs"]
  CR --> YX["YoutubeExplode"]
```

## Essayer
```bash
scoop install extras/youtubedownloader
yay -S youtubedownloader
```
Ou télécharger la version stable depuis la page des releases.

## Coût et pièges
Gratuit, MIT, financé par la communauté. Les paquets Scoop et AUR sont maintenus par la communauté et peuvent être en retard. Le README impose une déclaration politique implicite d'usage. Conditions d'utilisation de YouTube : non documenté.

## Ce que ce n'est pas
Pas une bibliothèque : c'est une application graphique (la bibliothèque est YoutubeExplode). Pas un outil data/IA.

## Alternatives
YoutubeExplode, la bibliothèque qui alimente l'application, pour un usage programmatique.

## Pour toi
Ignorer : utilitaire grand public ; si tu veux automatiser, YoutubeExplode est la brique concernée.

