---
schema: 1
depot: prof18/feed-flow
source_readme_sha: ce2e615f5a3b1505
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# prof18/feed-flow

> **Lecteur RSS multiplateforme** pour suivre ses sources sur mobile et ordinateur.

## Le problème
Suivre de nombreuses sources sans algorithme demande un lecteur synchronisé entre appareils.

## Ce que ça fait vraiment
Chronologie, mode lecture, hors ligne, filtres et mots bloqués.
Stockage local, Dropbox, Google Drive, iCloud, FreshRSS, Miniflux ou Feedbin.
Import et export OPML.

## Comment c'est branché
```mermaid
flowchart TD
  AND["androidApp"] --> SH["shared/"]
  DESK["desktopApp"] --> SH
  IOS["iosApp"] --> SH
  SH --> CORE["core/"]
  SH --> DB["database SQLDelight"]
  SH --> SY["feedSync/"]
```

## Essayer
Aucune commande d'installation documentée hors des magasins. Pour compiler sous Android :
```bash
cp config/dummy-google-services.json androidApp/src/debug/google-services.json
cp config/dummy-google-services.json androidApp/src/release/google-services.json
```

## Coût et pièges
Application gratuite à installer. La compilation demande des clés pour les synchronisations cloud.

## Ce que ce n'est pas
Ce n'est pas un agrégateur avec résumé automatique.
Ce n'est pas un serveur RSS.

## Alternatives
Aucune citée comme remplaçante ; FreshRSS et Miniflux sont des services auxquels il se connecte.

## Pour toi
Utile pour organiser ta veille IA sans algorithme, avec export OPML pour ne pas s'enfermer.

