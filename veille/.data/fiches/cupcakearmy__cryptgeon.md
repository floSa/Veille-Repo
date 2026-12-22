---
schema: 1
depot: cupcakearmy/cryptgeon
source_readme_sha: e14c71ed303e431e
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# cupcakearmy/cryptgeon

> **Service de notes** et fichiers éphémères chiffrés côté client, à héberger soi-même.

## Le problème
Envoyer un mot de passe ou un secret par messagerie le laisse traîner dans l'historique.

## Ce que ça fait vraiment
La note est chiffrée dans le navigateur ou la CLI (XChaCha20-Poly1305), le serveur ne voit pas la clé.
Elle expire après un nombre de vues ou une durée.
Stockage en mémoire seulement (Valkey ou Redis), interface web, CLI et extension Raycast.

## Comment c'est branché
```mermaid
flowchart TD
  F["packages/frontend"] --> S["packages/shared"]
  C["packages/cli"] --> S
  F --> B["packages/backend Rust"]
  C --> B
  D["Dockerfile"] --> B
  DC["docker-compose.yaml"] --> D
  T["test/web"] --> F
```

## Essayer
```bash
npx cryptgeon send text "This is a secret note"
```
Auto-hébergement : `docker-compose.yml` avec `valkey/valkey:7-alpine` et `cupcakearmy/cryptgeon:v3`.

## Coût et pièges
Gratuit ; HTTPS obligatoire. Limite par défaut de 1 KiB à relever pour des fichiers. Les notes disparaissent au redémarrage.

## Ce que ce n'est pas
Pas un coffre de secrets durable. Avec plusieurs instances, le nombre de vues peut être dépassé. La démo publique reste un tiers à qui confier le code servi.

## Alternatives
Aucun dépôt alternatif ; PrivNote est cité comme inspiration.

## Pour toi
À héberger pour partager des clés d'API dans une équipe : petit, simple et sans persistance.

