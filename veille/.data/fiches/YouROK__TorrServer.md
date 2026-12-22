---
schema: 1
depot: YouROK/TorrServer
source_readme_sha: 69ae48c2292ac7a7
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# YouROK/TorrServer

> Serveur qui diffuse des torrents en HTTP sans téléchargement préalable, pour écrans et lecteurs.

## Le problème
Regarder un contenu torrent impose d'attendre son téléchargement complet.
Les téléviseurs connectés gèrent mal ce protocole.

## Ce que ça fait vraiment
Il met en cache les pièces et les sert en HTTP, avec une taille de cache réglable.
Il offre une interface web, une API, la recherche Torznab, DLNA et un pare-feu par adresse IP.
Les builds gst ajoutent remuxage et transcodage HLS.
Un serveur MCP laisse un agent gérer les torrents.

## Comment c'est branché
```mermaid
flowchart TD
  srv["server/server.go"] --> web["server/web"]
  srv --> set["server/settings"]
  web --> tor["server/torr"]
  web --> gst["server/gstreamer"]
  srv --> bot["server/tgbot"]
  fe["web/src"] --> gen["gen_web.go"]
  gen --> web
```

## Essayer
```bash
docker run --rm -d --name torrserver -p 8090:8090 ghcr.io/yourok/torrserver:latest
```

## Coût et pièges
Gratuit ; par défaut le serveur écoute toutes les interfaces et l'authentification s'active avec `-a`.
La version gst exige GStreamer 1.22 ou plus récent.

## Ce que ce n'est pas
Pas un catalogue de contenus : il faut fournir les torrents ou des indexeurs.
La légalité de ce que tu diffuses reste à ta charge.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : serveur multimédia personnel ; seul son point MCP peut intéresser comme exemple d'outil exposé à un agent.

