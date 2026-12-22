---
schema: 1
depot: Christ9038/Ydisks-Xianyu-Helper
source_readme_sha: d4d0dec3a4afef5c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# Christ9038/Ydisks-Xianyu-Helper

> **Console auto-hébergée** gérant plusieurs comptes vendeurs Xianyu, pour petits commerçants de biens virtuels.

## Le problème
Suivre messages, commandes et livraisons sur plusieurs comptes à la main est lourd.

## Ce que ça fait vraiment
Connexion par QR, messagerie, synchronisation des produits et commandes, stock de codes et livraison automatique.
Règles de relance, réponses par mots-clés ou par IA compatible OpenAI, notifications multiples.
Données chiffrées en AES-256-GCM dans SQLite, MySQL ou PostgreSQL.

## Comment c'est branché
```mermaid
flowchart LR
  UI["React console"] --> API["Go / chi API"]
  API --> DB["Base SQL"]
  API --> MGR["manager.go"]
  MGR --> ENG["engine"]
  ENG --> WS["WebSocket Xianyu"]
  ENG --> AUTO["Automatisation"]
  ENG -.-> CHR["Playwright Chromium"]
```

## Essayer
```bash
git clone https://github.com/Christ9038/Ydisks-Xianyu-Helper.git
cd Ydisks-Xianyu-Helper
cp .env.example .env
docker compose up -d
```

## Coût et pièges
Gratuit ; clé d'IA à ta charge si tu actives les réponses. Sauvegarder `XIANYU_DATA_KEY`.
Projet non autorisé par Xianyu ni Alibaba : risque de blocage de compte, et le dépôt peut disparaître.

## Ce que ce n'est pas
Pas un outil officiel ni garanti dans la durée.
Destiné, selon l'auteur, à l'apprentissage et à la recherche.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : très lié à une plateforme chinoise et à des interfaces non officielles, donc risqué et hors de ton périmètre.

