---
schema: 1
depot: TsukemonoGit/lumilumi
source_readme_sha: 42b3f5926cb9ea7c
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# TsukemonoGit/lumilumi

> **Client web Nostr** en SvelteKit, disponible en anglais et japonais, pour utilisateurs du protocole.

## Le problème
Lire et publier sur Nostr demande un client qui gère relais et types d'évènements.

## Ce que ça fait vraiment
Affiche notes, articles NIP-23, sondages et lieux, avec partage d'images et mode sans images.
Des stores interrogent les relais, une route API récupère les aperçus OGP.
Un service worker en fait une PWA.

## Comment c'est branché
```mermaid
flowchart TD
  R["src/routes"] --> C["src/lib/components"]
  C --> NE["components/NostrElements"]
  NE --> S["src/lib/stores"]
  S --> F["src/lib/func"]
  C --> API["api/ogp"]
  SW["src/service-worker.ts"] --> R
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Le partage depuis le menu système demande Edge sous Windows ou Chrome sous Android ; NIP-46 via Amber sur Android.

## Ce que ce n'est pas
Pas un relais : il dépend de relais existants.
L'auto-hébergement n'est pas documenté.

## Alternatives
Non documenté.

## Pour toi
À ignorer : client de réseau social, sans intérêt pour la data ou l'IA.

