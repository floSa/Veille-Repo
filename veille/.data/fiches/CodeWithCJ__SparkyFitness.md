---
schema: 1
depot: CodeWithCJ/SparkyFitness
source_readme_sha: ea5c746965533e37
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: ignorer
---

# CodeWithCJ/SparkyFitness

> **Suivi auto-hébergé de nutrition, sport et santé**, pour qui veut garder ses données.

## Le problème
Couvrir nutrition, musculation et sommeil demande plusieurs abonnements qui gardent les données chez eux.

## Ce que ça fait vraiment
Serveur, interface web, applications mobiles et montres.
Synchronise Apple Health, Health Connect, Garmin, Fitbit, Withings et d'autres.
Profils familiaux, rapports et import CSV.
Saisie par conversation ou photo en bêta, serveur MCP avec ton propre modèle.

## Comment c'est branché
```mermaid
flowchart TD
  FRONT["Frontend/src"] --> R["routes"]
  MOB["Mobile/src"] --> R
  GAR["Garmin/main.py"] --> R
  R --> S["services"]
  S --> M["models"]
  M --> DB["db"]
  SH["shared/src"] --> R
```

## Essayer
```bash
mkdir sparkyfitness && cd sparkyfitness
curl -L -o docker-compose.yml https://raw.githubusercontent.com/CodeWithCJ/SparkyFitness/main/docker/docker-compose.prod.yml
curl -L -o .env https://raw.githubusercontent.com/CodeWithCJ/SparkyFitness/main/docker/.env.simple.example
docker compose pull && docker compose up -d
```
Remplacer les valeurs du `.env` avant le démarrage.

## Coût et pièges
Gratuit pour un usage non commercial ; le commercial demande une autorisation. Changements cassants possibles : lire les notes de version.

## Ce que ce n'est pas
Ce n'est pas de l'open source : le code est seulement disponible.
Il ne mesure pas sommeil ni glycémie, il importe ces données.

## Alternatives
- wger : auto-hébergé aussi, cité dans le comparatif.

## Pour toi
Ignorer côté métier : usage personnel, et la licence interdit une réutilisation commerciale libre.

