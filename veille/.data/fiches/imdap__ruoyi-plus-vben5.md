---
schema: 1
depot: imdap/ruoyi-plus-vben5
source_readme_sha: b2156c901ed98314
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# imdap/ruoyi-plus-vben5

> **Front d'administration Vue** pour le backend RuoYi-Vue-Plus, à destination des développeurs.

## Le problème
Un backend d'administration a besoin d'une interface complète : menus, droits, locataires.

## Ce que ça fait vraiment
Interface basée sur Vben 5 et antdv-next, avec chiffrement RSA optionnel des échanges.
L'application `apps/web-antd` assemble des packages partagés, compilée via Turbo.
Des fichiers de déploiement Docker et nginx sont fournis.
La branche vise le backend `v5`, pas le `v6`.

## Comment c'est branché
```mermaid
flowchart TD
  TB["turbo.json"] --> WA["apps/web-antd"]
  WA --> EF["packages/effects"]
  EF --> CO["packages/@core"]
  WA --> ST["packages/stores"]
  WA --> VC["internal/vite-config"]
  DP["scripts/deploy"] --> WA
```

## Essayer
```bash
git clone https://github.com/imdap/ruoyi-plus-vben5.git
cd ruoyi-plus-vben5
pnpm install
pnpm dev:antd
pnpm build:antd
```

## Coût et pièges
Node supérieur à 22.16 et pnpm obligatoires ; backend Java RuoYi-Plus requis.
Changer les clés RSA et le compte de démonstration ; documentation en chinois.

## Ce que ce n'est pas
Pas le backend. Pas à utiliser pour un nouveau projet v6, incompatible.

## Alternatives
- bell-plus : version v6 en cours de développement, déconseillée pour de nouveaux projets.

## Pour toi
Ignorer : interface d'administration liée à un backend Java précis, sans apport data.

