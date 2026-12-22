---
schema: 1
depot: valkey-io/valkey-swift
source_readme_sha: b8f1ff277f2dffbf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: ignorer
---

# valkey-io/valkey-swift

> **Client Swift** pour Valkey, en instance seule ou en cluster.

## Le problème
Parler à Valkey depuis Swift demande de gérer le protocole, le pool de connexions et le routage en cluster.

## Ce que ça fait vraiment
Envoie des commandes typées, en pipeline ou en transaction MULTI/EXEC.
Loue des connexions d'un pool et encode en RESP3.
Route les clés par slot en cluster et suit les changements de topologie.
Gère Pub/Sub sur une connexion dédiée et Sentinel.

## Comment c'est branché
```mermaid
flowchart TD
  app["Application"] --> client["ValkeyClient.swift"]
  app --> cluster["ValkeyClusterClient.swift"]
  client --> node["ValkeyNodeClient.swift"]
  cluster --> node
  node --> pool["ConnectionPool.swift"]
  pool --> enc["ValkeyCommandEncoder.swift"]
  enc --> server["Serveur Valkey"]
```

## Essayer
Aucune commande documentée ; le README montre seulement du code Swift.

## Coût et pièges
Il faut un serveur Valkey (ou Redis jusqu'à 7.2.4) et lancer `run()` en tâche de fond.
En cluster, une transaction impose des clés dans le même slot.

## Ce que ce n'est pas
Pas un serveur Valkey.
La compatibilité avec les Redis récents n'est pas garantie.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : utile seulement pour du code serveur en Swift, ce qui est rare en data ou MLOps.

