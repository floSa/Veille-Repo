---
schema: 1
depot: krishnassh/gophertube
source_readme_sha: cb14adedfe099de8
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# krishnassh/gophertube

> Client YouTube en terminal pour chercher et lire des vidéos avec mpv et yt-dlp.

## Le problème
Lire YouTube dans un navigateur pèse lourd sur une machine modeste.

## Ce que ça fait vraiment
`main.go` lit une config TOML et affiche des menus fzf. La recherche scrape YouTube sans clé d'API, la lecture passe par mpv, les téléchargements par yt-dlp, avec aperçu des miniatures via chafa. Recherche de playlists, qualité au choix, menu des téléchargements, 8 thèmes.

## Comment c'est branché
```mermaid
flowchart TD
  A["main.go"] --> B["internal/cli/app.go"]
  B --> C["internal/cli/fzf.go"]
  C --> D["internal/cli/player.go"]
  C --> E["internal/cli/downloads.go"]
  B --> F["internal/services/ytscrape.go"]
  F --> G["internal/services/playlist.go"]
```

## Essayer
```bash
curl -sSL https://raw.githubusercontent.com/KrishnaSSH/GopherTube/main/install.sh | bash
gophertube
```

## Coût et pièges
Gratuit, sans clé d'API. Il faut installer fzf, chafa, mpv et yt-dlp (ffmpeg en option). Go 1.26+ seulement pour compiler. Le README fait aussi la promotion d'une cryptomonnaie « GTUBE » sur pump.fun.

## Ce que ce n'est pas
Pas un outil officiel : il scrape le site, donc il casse dès que YouTube change sa page. Le paquet AUR binaire n'est pas maintenu par l'auteur.

## Alternatives
Aucune alternative nommée dans le README (il s'appuie sur yt-dlp et mpv).

## Pour toi
À ignorer : lecteur de loisir, dépendant d'un scraping fragile et sans rapport avec la data ou le MLOps.

