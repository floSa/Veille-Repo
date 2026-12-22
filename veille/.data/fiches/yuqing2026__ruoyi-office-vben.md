---
schema: 1
depot: yuqing2026/ruoyi-office-vben
source_readme_sha: b22a6d06fe52f1f9
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# yuqing2026/ruoyi-office-vben

> **Front Vue 3 d'une plateforme de gestion d'entreprise** pour PME (OA, CRM, ERP, RH).

## Le problème
Les PME multiplient des outils séparés dont les données ne communiquent pas.

## Ce que ça fait vraiment
Le dépôt contient le front basé sur Vben Admin, décliné en plusieurs applications selon la bibliothèque d'interface, avec paquets partagés et build Turbo. Le back Spring Cloud décrit au README (workflow, IA, multi-locataire) n'est pas dans cette arborescence.

## Comment c'est branché
```mermaid
flowchart TD
  ANTD["web-antd"] --> EFF["packages/effects"]
  ELE["web-ele"] --> EFF
  EFF --> CORE["packages/@core"]
  ANTD --> VITE["internal/vite-config"]
  TURBO["turbo.json"] --> ANTD
  DEP["scripts/deploy"] --> ANTD
```

## Essayer
```bash
cd ruoyi-office-vben
pnpm install
npm run dev:antd
```

## Coût et pièges
Le back demande JDK 17/21, MySQL, Redis et Nacos. Le README en chinois pousse à contacter l'auteur par WeChat ; l'URL de clonage est un gabarit (`your-org`).

## Ce que ce n'est pas
Ce n'est pas un système complet à lui seul. Les gains annoncés ne sont étayés par aucune mesure.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : progiciel de gestion sans apport data ou IA démontrable dans ce dépôt de front.

