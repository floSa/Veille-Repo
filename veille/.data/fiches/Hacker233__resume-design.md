---
schema: 1
depot: Hacker233/resume-design
source_readme_sha: 7efb96f36647e5d3
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# Hacker233/resume-design

> Frontend d'un site chinois de création de CV par glisser-déposer.

## Le problème
Mettre en page un CV soigné et l'exporter en PDF sans outil de mise en page.

## Ce que ça fait vraiment
Deux concepteurs : un centré sur le CV, un autre libre par blocs.
Export PDF et JSON, thèmes modifiables, modèles Word et PPT.
Vue 3 côté client ; le site complet inclut comptes et administration.

## Comment c'est branché
```mermaid
flowchart TD
  AP["src/App.vue"] --> VW["src/views"]
  VW --> OP["src/options"]
  VW --> MT["src/material"]
  VW --> HT["src/http"]
  SD["ssr-data"] --> GP["generate-prerender-data.ts"]
  VC["vite.config.ts"] --> DK["Dockerfile"]
```

## Essayer
```bash
git clone https://github.com/huajian-pro/resume-design.git
cd resume-design
pnpm install
pnpm dev
```

## Coût et pièges
Node 16 ou plus. Sans backend propre, l'application se connecte au serveur officiel ; le code backend s'obtient via le site de l'auteur.

## Ce que ce n'est pas
Pas une application complète auto-hébergeable : le backend n'est pas dans ce dépôt.
Documentation en chinois.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : générateur de CV dépendant d'un serveur tiers, sans intérêt technique pour toi.

