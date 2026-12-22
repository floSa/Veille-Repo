---
schema: 1
depot: jscraftcamp/website
source_readme_sha: 2642a6debb0080b9
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# jscraftcamp/website

> **Site statique** de la conférence JS CraftCamp, pour ses organisateurs et contributeurs.

## Le problème
Publier événement, sponsors et participants d'une conférence sans serveur à maintenir.

## Ce que ça fait vraiment
Site SvelteKit construit avec `adapter-static`. Les participants sont des fichiers JSON validés par un schéma généré. Les événements, l'équipe et les sponsors viennent de fichiers de configuration TypeScript.

## Comment c'est branché
```mermaid
flowchart TD
  HOME["routes/+page.svelte"] --> COMP["lib/components"]
  PART["participants/+page.server.ts"] --> LIB["participants.ts"]
  LIB --> DATA["participants/"]
  GEN["create-json-schema.ts"] --> SCH["participant-schema.ts"]
  SCH --> LIB
  COMP --> CONF["config/event.ts"]
```

## Essayer
```bash
corepack enable
pnpm install
pnpm run dev
pnpm run test
```

## Coût et pièges
Gratuit ; utiliser la version de pnpm fixée dans `package.json`. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un modèle de site de conférence réutilisable.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : site d'événement sans rapport avec data ou IA, hormis l'idée de valider des données par schéma.

