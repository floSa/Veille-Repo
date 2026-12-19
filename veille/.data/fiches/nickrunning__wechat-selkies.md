---
schema: 1
depot: nickrunning/wechat-selkies
source_readme_sha: 256d66c1fc9d51fc
ecrite_le: 2026-12-19
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nickrunning/wechat-selkies

> Client WeChat et QQ Linux dans Docker, utilisable depuis un navigateur grâce à Selkies WebRTC.

## Le problème
Utiliser WeChat ou QQ sur un serveur ou à distance oblige à installer le client localement.

## Ce que ça fait vraiment
Empaquette le client Linux officiel dans une image Docker, affiché dans le navigateur par Selkies (AMD64 et ARM64). Gère persistance, transfert de fichiers, saisie chinoise et GPU optionnel. Une API (`/api/pelorus/`) et un skill permettent à un agent d'ouvrir une conversation, de lire les messages visibles ou d'en envoyer.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  B["Navigateur"] -->|"HTTPS :3001"| SEL["Selkies WebRTC"]
  SEL --> WX["Client WeChat / QQ Linux"]
  API["API Pelorus"] --> WX
  AG["Agent + skill"] --> API
  CFG[("./config")] --- WX
```

## Essayer
```bash
docker run -it --env-file .env -p 3001:3001 -v ./config:/config ghcr.io/nickrunning/wechat-selkies:latest
docker compose up -d
npx skills add nickrunning/wechat-selkies --skill wechat-selkies
```

## Coût et pièges
Gratuit. Un `.env` avec un `PASSWORD` non vide est nécessaire. Sauvegarder `/config` avant une mise à jour. WeChat peut redemander un scan de QR code. Le projet n'est pas affilié à Tencent et déclare un usage non commercial.

## Ce que ce n'est pas
Pas un client alternatif : c'est l'application officielle derrière un navigateur. Donner un agent accès à ta messagerie via l'API est un risque à évaluer. Le README est en chinois.

## Alternatives
xiaoheiCat/docker-wechat-sogou-pinyin : cité dans les liens, autre image Docker de WeChat.

## Pour toi
À ignorer pour un profil data, IA ou MLOps : utilitaire de messagerie sans rapport avec ton travail.

