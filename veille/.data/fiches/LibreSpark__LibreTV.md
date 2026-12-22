---
schema: 1
depot: LibreSpark/LibreTV
source_readme_sha: a07827a76978b836
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# LibreSpark/LibreTV

> **Application web auto-hébergée** agrégeant recherche et lecture de vidéos depuis des sources tierces configurées.

## Le problème
Les sources de vidéo à la demande et les listes IPTV sont dispersées.
Il faut chercher site par site et comparer soi-même la qualité.

## Ce que ça fait vraiment
Recherche en parallèle côté serveur sur des API de type Apple CMS, et regroupement des titres identiques.
Lecture HLS et HTTP-FLV, listes M3U avec guide des programmes, reprise de lecture stockée dans le navigateur.
Proxy protégé contre le SSRF, accès par mot de passe avec limitation de débit.

## Comment c'est branché
```mermaid
flowchart TD
  H["src/app/page.tsx"] --> S["api/search/route.ts"]
  S --> C["lib/cms-parser.ts"]
  H --> W["watch/page.tsx"]
  W --> P["player-shell.tsx"]
  P --> X["api/proxy/route.ts"]
  X --> G["lib/ssrf.ts"]
  L["live/page.tsx"] --> T["api/live/stream/route.ts"]
```

## Essayer
```bash
echo "PASSWORD=your-password" > .env
docker compose pull && docker compose up -d
```

## Coût et pièges
`PASSWORD` obligatoire. En production, HTTPS est nécessaire, sinon le cookie de session est rejeté et la connexion semble échouer.
La licence AGPL-3.0 impose de partager les modifications d'un service en réseau.

## Ce que ce n'est pas
Il ne fournit ni héberge aucune vidéo ni chaîne : la légalité du contenu dépend des sources ajoutées.
Les sources TVBOX à moteur Spider sont ignorées.

## Alternatives
- LunaTV : agrégateur Next.js avec stockage Redis ou Upstash.
- WarHutTV : agrégateur auto-hébergé en Go et React.

## Pour toi
À ignorer : loisir de streaming au statut juridique dépendant des sources, sans rien à réutiliser pour un métier data ou MLOps.

