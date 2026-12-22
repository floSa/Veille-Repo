---
schema: 1
depot: zyronon/douyin
source_readme_sha: 74d8aef177f48c15
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, licence à clauses commerciales, mainteneur unique]
verdict: ignorer
---

# zyronon/douyin

> **Imitation mobile de TikTok** en Vue 3, pour apprendre le front-end.

## Le problème
Obtenir sur le web la fluidité d'une application native de vidéos courtes est un exercice difficile à apprendre sans exemple complet.

## Ce que ça fait vraiment
Une application Vue 3, Vite et Pinia avec fil vidéo, profil, messages et boutique.
Il n'y a pas de vrai serveur : `axios-mock-adapter` intercepte les appels et renvoie du JSON local.
Les vidéos proviennent de créateurs Douyin, les images de notes Xiaohongshu.
Une série d'articles explique les composants.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.ts"] --> app["App.vue"]
  main --> router["router/index.ts"]
  router --> home["pages/home/index.vue"]
  home --> player["BaseVideo.vue"]
  app --> store["store/pinia.ts"]
  store --> user["api/user.ts"]
  user --> req["utils/request.ts"]
```

## Essayer
```bash
docker run -d -p 80:80 ghcr.io/zyronon/douyin-vue:latest
git clone https://github.com/zyronon/douyin.git
cd douyin
npm install
npm run dev
```

## Coût et pièges
Gratuit. Il faut cloner avec git (le zip ne fonctionne pas) et passer le navigateur en mode mobile.
Le README interdit l'usage commercial ; le contenu vidéo appartient à des tiers.

## Ce que ce n'est pas
Pas un réseau social utilisable : aucune vraie API, aucun stockage, aucune recommandation.
L'auteur parle d'un projet en début de développement.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : exercice de front-end mobile sans moteur de recommandation ni donnée exploitable pour un profil data ou IA.

