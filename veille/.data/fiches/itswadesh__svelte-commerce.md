---
schema: 1
depot: itswadesh/svelte-commerce
source_readme_sha: 3369685b2328a142
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# itswadesh/svelte-commerce

> **Vitrine** e-commerce headless en SvelteKit, branchée sur des plateformes marchandes existantes.

## Le problème
Refaire une boutique rapide oblige à recoder l'interface pour chaque plateforme.

## Ce que ça fait vraiment
Interface PWA dont les services passent par un connecteur par plateforme (26 annoncés, couverture très variable). Par défaut, elle utilise l'API de démonstration Litekart.

## Comment c'est branché
```mermaid
flowchart TD
  R["src/routes"] --> L["src/lib services"]
  V["vite.config.ts alias connector"] --> L
  K["kitcommerce.config.ts"] --> L
  E[".env.example"] --> V
  L --> B["backend marchand"]
```

## Essayer
```bash
git clone https://github.com/itswadesh/svelte-commerce.git
cd svelte-commerce
cp .env.example .env
npm install
npm run dev
```

## Coût et pièges
Backend à fournir, avec des réglages propres à chacun. Aucun connecteur n'a été testé sur une instance de production, selon le README.

## Ce que ce n'est pas
Ni un backend ni une plateforme marchande. Seul Litekart est complet.

## Alternatives
non documenté

## Pour toi
À ignorer : sujet e-commerce, hors data et IA, avec des connecteurs non éprouvés.

