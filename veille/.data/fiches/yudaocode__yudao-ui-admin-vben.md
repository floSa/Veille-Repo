---
schema: 1
depot: yudaocode/yudao-ui-admin-vben
source_readme_sha: 7e41519b5470e9b2
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# yudaocode/yudao-ui-admin-vben

> **Console d'administration Vue 3** en chinois, frontal du socle de développement rapide Yudao.

## Le problème
Construire à la main les écrans de droits, de flux et de gestion d'une application métier est long.

## Ce que ça fait vraiment
Monorepo pnpm basé sur vue-vben-admin, décliné en Ant Design Vue, Element Plus, Naive UI et TDesign. Écrans pour utilisateurs, rôles, locataires, workflows, paiements, rapports, ERP, CRM, IA et IoT. La logique vit dans un backend Java séparé.

## Comment c'est branché
```mermaid
flowchart TD
  TB["turbo.json"] --> VT["internal/vite-config/"]
  VT --> AN["apps/web-antd/"]
  AN --> EF["packages/effects/"]
  EL["apps/web-ele/"] --> EF
  EF --> CO["packages/@core/"]
  EF --> LO["packages/locales/"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à une documentation de démarrage.

## Coût et pièges
Node 22.18 ou plus et pnpm 11 obligatoire. Sans le backend Spring Boot ou Spring Cloud, les écrans ne servent à rien.

## Ce que ce n'est pas
Pas une application autonome. Documentation essentiellement en chinois.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : c'est de la gestion d'entreprise full stack Java et Vue, loin de la data et du MLOps.

