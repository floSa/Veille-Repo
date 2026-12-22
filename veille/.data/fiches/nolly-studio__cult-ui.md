---
schema: 1
depot: nolly-studio/cult-ui
source_readme_sha: 8d44cddd3000a681
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# nolly-studio/cult-ui

> **Des composants React animés** à copier dans un projet shadcn/ui, pour développeurs front.

## Le problème
Les composants shadcn/ui de base restent sobres, et écrire soi-même des animations soignées prend du temps.
On veut récupérer le code, pas dépendre d'un paquet opaque.

## Ce que ça fait vraiment
Plus de 150 composants animés distribués comme éléments d'un registre shadcn : la CLI copie la source dans le projet.
Ils s'appuient sur Tailwind CSS v4, les jetons de thème shadcn et, pour la plupart, Motion.
Le site `apps/www` contient les composants et leur documentation, avec `llms.txt` et des pages en `.md` pour les agents.
Le dépôt est un monorepo pnpm piloté par Turborepo.

## Comment c'est branché
```mermaid
flowchart TD
  pkg["package.json et pnpm-workspace.yaml"] --> turbo["turbo.json"]
  turbo --> www["apps/www : composants et docs"]
  tw["tailwind.config.cjs"] --> www
  cs[".changeset config.json"] --> www
  agents[".agents skills"] --> www
  husky[".husky commit-msg"] --> pkg
```

## Essayer
```bash
npx shadcn@latest add https://www.cult-ui.com/r/shift-card.json
npx shadcn@latest add @cult-ui/shift-card
```

## Coût et pièges
Composants gratuits ; les applications IA complètes sont un produit séparé (AI SDK Agents) qui finance le projet.
Chaque composant a ses propres dépendances, et le code copié devient le vôtre à maintenir.

## Ce que ce n'est pas
Ce n'est pas un paquet npm qu'on met à jour d'un bloc : les correctifs ne suivent pas tout seuls.
Ce n'est pas non plus une bibliothèque IA, malgré les offres mises en avant dans le README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu construis une interface React pour une démo IA : c'est de l'habillage front, sans apport data ou MLOps.

