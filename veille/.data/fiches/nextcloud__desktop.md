---
schema: 1
depot: nextcloud/desktop
source_readme_sha: 74ac02ae866a842b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# nextcloud/desktop

> Application de bureau qui synchronise les fichiers d'un serveur Nextcloud sur Windows, macOS, Linux.

## Le problème
Sans client, les fichiers d'un Nextcloud se transfèrent à la main par le navigateur. Les copies locales divergent vite.

## Ce que ça fait vraiment
Le moteur `libsync` détecte les changements et synchronise les fichiers avec le serveur. Il est piloté par une interface Qt ou par un client en ligne de commande. Des extensions l'intègrent aux explorateurs de fichiers des différents systèmes. Le code est en C++ compilé avec CMake.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["src/gui"] --> SYNC["src/libsync"]
  CMD["src/cmd"] --> SYNC
  SYNC --> CS["src/csync"]
  SYNC --> COM["src/common"]
  SHI["shell_integration"] --> GUI
```

## Essayer
Le client s'installe depuis la page officielle. Pour un serveur de test :
```bash
docker run --rm --publish 8080:80 --env SQLITE_DATABASE=nextcloud.sqlite --env NEXTCLOUD_ADMIN_USER=admin --env NEXTCLOUD_ADMIN_PASSWORD=admin nextcloud
```

## Coût et pièges
Il faut un serveur Nextcloud, auto-hébergé ou loué. Compiler demande Qt6, OpenSSL, SQLite et CMake.

## Ce que ce n'est pas
Ce n'est pas le serveur. Ce n'est pas un outil de versionnement de jeux de données.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si votre équipe utilise déjà Nextcloud : c'est alors un simple client à installer, pas un sujet de veille.

