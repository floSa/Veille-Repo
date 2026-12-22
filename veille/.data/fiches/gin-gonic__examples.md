---
schema: 1
depot: gin-gonic/examples
source_readme_sha: 6ef5d6432f9e9df7
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# gin-gonic/examples

> **Petits programmes Go prêts à lancer** illustrant les cas d'usage du framework web Gin.

## Le problème
La documentation d'un framework ne montre pas toujours comment assembler un cas concret.

## Ce que ça fait vraiment
Un dossier par cas : routes, envoi de fichiers, WebSocket, événements serveur, gRPC, OpenTelemetry, OIDC, arrêt propre.
Chaque exemple est autonome.

## Comment c'est branché
```mermaid
flowchart TD
  B1["basic/main.go"] --> B2["group-routes"]
  B1 --> R1["websocket/server"]
  R1 --> R3["realtime-chat"]
  B1 --> I1["grpc/example1"]
  I1 --> I2["otel/main.go"]
  I3["oidc/main.go"] --> I4["graceful-shutdown"]
```

## Essayer
Aucune commande documentée ; le README renvoie à la documentation de Gin.

## Coût et pièges
Gratuit ; il faut connaître et installer Go.

## Ce que ce n'est pas
Pas un squelette de production : chaque exemple isole un seul point.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À consulter si tu sers un modèle derrière une API en Go ; sinon hors champ.

