---
schema: 1
depot: tianyaxiang/NavSphere
source_readme_sha: 8d789b61c7c72713
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# tianyaxiang/NavSphere

> **Portail de liens et de vidéos** administrable, dont les données vivent dans un dépôt GitHub.

## Le problème
Des favoris et des vidéos éparpillés sont durs à classer et à partager.

## Ce que ça fait vraiment
Application Next.js avec page publique et back-office pour catégories, sites et vidéos Bilibili ou YouTube.
Les données sont des fichiers JSON lus et écrits dans GitHub.
La connexion passe par GitHub OAuth.

## Comment c'est branché
```mermaid
flowchart TD
  AD["src/app/admin"] --> AN["api/navigation/route.ts"]
  AD --> AV["api/videos/route.ts"]
  AN --> GH["src/lib/github.ts"]
  AV --> GH
  GH --> NJ["navigation.json"]
  GH --> VJ["videos.json"]
  AU["api/auth"] --> AC["auth.ts"]
```

## Essayer
```bash
git clone https://github.com/tianyaxiang/NavSphere.git
cd NavSphere
pnpm install
cp .env.example .env.local
pnpm dev
```

## Coût et pièges
Node 20, application OAuth GitHub et jeton à créer. Hébergement sur Cloudflare, Vercel ou Docker.
Restreindre les droits du jeton.

## Ce que ce n'est pas
Ce n'est pas une base de données : tout repose sur GitHub.
Ce n'est pas un hébergeur de vidéos.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un portail de favoris qui n'apporte rien à un travail data ou MLOps.

