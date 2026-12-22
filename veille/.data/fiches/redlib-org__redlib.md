---
schema: 1
depot: redlib-org/redlib
source_readme_sha: d3ee6cf4b0d5a619
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# redlib-org/redlib

> Frontal web privé pour lire Reddit sans JavaScript, publicité ni pistage, à héberger soi-même.

## Le problème
Lire Reddit expose adresse IP, appareil et historique au service. Le site officiel est aussi lourd et chargé de publicité.

## Ce que ça fait vraiment
Un serveur Rust interroge Reddit avec un jeton OAuth imitant le client Android, puis rend des pages HTML. Toutes les requêtes, médias compris, passent par le serveur. La lecture est celle d'un visiteur non connecté. Réglages par variables d'environnement, RSS en option.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.rs"] --> S["src/server.rs"]
  S --> SR["src/subreddit.rs"]
  S --> P["src/post.rs"]
  SR --> C["src/client.rs"]
  P --> C
  C --> O["src/oauth.rs"]
  P --> T["templates/post.html"]
```

## Essayer
```bash
docker pull quay.io/redlib/redlib:latest
docker run -d --name redlib -p 8080:8080 quay.io/redlib/redlib:latest
```

## Coût et pièges
Gratuit, à héberger. L'imitation du client officiel pour éviter les limites peut casser dès que Reddit change ses règles.

## Ce que ce n'est pas
Ce n'est ni un client pour publier ni une API de collecte de données. La licence AGPL oblige à partager les modifications d'un service exposé.

## Alternatives
- Teddit : plus proche de l'ancien design de Reddit.

## Pour toi
À ignorer : confort de lecture privé, fragile face à Reddit, et pas une source de données exploitable proprement.

