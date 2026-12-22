---
schema: 1
depot: oku-ui/primitives
source_readme_sha: 7605183d74c7a819
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# oku-ui/primitives

> **Composants d'interface Vue** sans style imposé, accessibles, pour construire un système de design.

## Le problème
Écrire soi-même un menu, une boîte de dialogue ou un curseur accessibles prend du temps.
Les bibliothèques stylées imposent leur apparence.

## Ce que ça fait vraiment
Le monorepo pnpm fournit des primitives Vue dans `packages/core`, inspirées de Radix.
La liste du README marque la plupart comme terminées ; Form n'est pas commencé, Select et NavigationMenu sont en cours.
Des démos vivent dans Storybook, un site de documentation et un playground Nuxt.

## Comment c'est branché
```mermaid
flowchart TD
  ws["pnpm-workspace.yaml"] --> core["packages/core"]
  ws --> plugins["packages/plugins"]
  nx["nx.json et turbo.json"] --> scripts["scripts_c"]
  scripts --> core
  core --> storybook[".storybook"]
  core --> comps[".docs/components"]
  core --> play["playground/nuxt-app"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, licence MIT. Il faut un projet Vue et Node.
La colonne des tests et de la documentation est presque vide : vérifier la qualité avant d'adopter.

## Ce que ce n'est pas
Ce n'est pas un kit prêt à l'emploi avec thème.
Ce n'est pas utilisable hors Vue.

## Alternatives
Aucune n'est proposée comme remplacement ; Radix Vue et Headless UI sont seulement crédités.

## Pour toi
À ignorer pour un profil data, car c'est de la brique front Vue et tes interfaces de démo passent rarement par là.

