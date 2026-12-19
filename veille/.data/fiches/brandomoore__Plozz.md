---
schema: 1
depot: brandomoore/Plozz
source_readme_sha: ba7f731deee358cf
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, télémétrie]
verdict: ignorer
---

# brandomoore/Plozz

> Lecteur multimédia pour Apple TV, iPhone et iPad, qui fusionne Jellyfin, Plex, Emby et partages réseau.

## Le problème
Ta vidéothèque est répartie entre serveurs et partages réseau, avec une application par source.

## Ce que ça fait vraiment
Fusionne en une bibliothèque Jellyfin, Plex, Emby, Silo et des partages SMB, WebDAV, NFS, SFTP ou FTP. Lit audio et vidéo, télévision en direct (M3U, Xtream), téléchargements hors ligne, sous-titres doubles, profils et synchronisation iCloud. Se connecte à Trakt, Last.fm, Seerr et d'autres.

## Comment c'est branché
```mermaid
flowchart LR
    A["Plozz : tvOS, iOS, iPadOS"] --> B["Jellyfin, Plex, Emby, Silo"]
    A --> C["Partages SMB, WebDAV, NFS"]
    A --> D["IPTV : M3U, Xtream"]
    A --> E["iCloud : synchronisation"]
    A --> F["Suivi : Trakt, Last.fm"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
Aucune commande documentée dans ce README. Installer « Plozz Player » sur tvOS, iOS ou iPadOS 18 ou plus, puis connecter un serveur, un partage ou une source IPTV.

## Coût et pièges
Gratuit, sans publicité. Les diagnostics Sentry sont facultatifs et désactivés par défaut. Il faut l'écosystème Apple (iOS 18+). Le code est écrit avec des agents IA, selon l'auteur. 189 issues ouvertes.

## Ce que ce n'est pas
Ne fournit ni films, ni musique, ni chaînes, ni abonnement. Le multi-format dépend de ton serveur ; la musique mobile est en TestFlight.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : lecteur multimédia domestique sur Apple, sans rapport avec un travail data, IA ou MLOps.

