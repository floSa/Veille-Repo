---
schema: 1
depot: roimdev/roim-picx
source_readme_sha: beda4618f81a3096
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer, service tiers, Node]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# roimdev/roim-picx

> **Hébergeur d'images auto-déployé sur Cloudflare, pour particuliers voulant leur propre stockage.**

## Le problème
Les hébergeurs d'images gratuits peuvent supprimer ou restreindre les fichiers.

## Ce que ça fait vraiment
Interface Vue 3 et API Hono sur Pages Functions : envoi par lots, dossiers, albums, partage protégé, expiration.
Stocke les fichiers dans R2, les métadonnées dans D1, les sessions dans KV.
Connexion par jeton, GitHub, Google ou Steam ; stockage Hugging Face en option.

## Comment c'est branché
```mermaid
flowchart TD
  VW["UploadImages.vue"] --> RQ["utils/request.ts"]
  RQ --> RO["functions/rest route.ts"]
  RO --> AU["middleware/auth.ts"]
  AU --> UP["routes/upload.ts"]
  UP --> ST["storage.ts"]
  ST --> R2["R2 et D1"]
```

## Essayer
```bash
npx wrangler d1 execute <YOUR_DATABASE_NAME> --remote --file=./migrations/0001_init.sql
```
Le reste se fait par fork et création d'un projet Cloudflare Pages.

## Coût et pièges
Quotas gratuits annoncés : 10 Go, 100 000 accès par jour ; au-delà, facturation Cloudflare.
La démo publique efface ses données et ne doit pas servir en production.

## Ce que ce n'est pas
Pas un serveur à héberger chez soi : tout repose sur Cloudflare.
La documentation est en chinois.

## Alternatives
- realByg/cfworker-kv-image-hosting : version plus simple sur Workers KV, citée comme inspiration.

## Pour toi
À surveiller : exemple compact de R2, D1 et fonctions serverless, réutilisable pour servir des artefacts.

