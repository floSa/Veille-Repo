---
schema: 1
depot: spacebarchat/server
source_readme_sha: eecde756cb475875
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# spacebarchat/server

> **Serveur auto-hébergé compatible Discord**, pour qui veut sa propre instance.

## Le problème
Le backend Discord est fermé : impossible de l'héberger ou de l'étendre.

## Ce que ça fait vraiment
Réimplémente l'API HTTP, la passerelle WebSocket, le CDN et le serveur WebRTC.
Fournit une API d'administration, un SDK et des tests de bout en bout en C#.
Vise la compatibilité avec les bots et clients existants, encore partielle.

## Comment c'est branché
```mermaid
flowchart TD
  NG["nginx.conf"] --> API["src/api"]
  NG --> GW["src/gateway"]
  API --> ST["src/schemas"]
  GW --> ST
  API --> DB["src/database"]
  GW --> DB
  AD["extra/admin-api"] --> DB
```

## Essayer
Aucune commande documentée dans le README ; l'installation est décrite dans la documentation externe.

## Coût et pièges
Gratuit mais sous AGPL-3.0 : les modifications servies en réseau doivent être publiées. Tous les clients ne se connectent pas.

## Ce que ce n'est pas
Pas un produit Discord.
Pas une compatibilité complète : des écarts subsistent.

## Alternatives
Aucune alternative nommée dans le README pour le serveur.

## Pour toi
À ignorer : messagerie communautaire à exploiter soi-même, sans apport data ou IA.

