---
schema: 1
depot: midudev/la-velada-web-oficial
source_readme_sha: 8df66044801c62d2
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# midudev/la-velada-web-oficial

> **Site** Astro officiel de La Velada, soirée de boxe entre streamers.

## Le problème
Présenter au public les combats, les participants et la billetterie de l'événement.

## Ce que ça fait vraiment
Pages de combats et de boxeurs alimentées par des constantes, pronostics avec base de données et authentification Twitch, archives des éditions passées. Stack Astro, TypeScript, Tailwind.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.astro"] --> S["src/sections"]
  B["boxeadores/[id].astro"] --> C["src/consts"]
  P["pronosticos.astro"] --> A["api/predictions.ts"]
  A --> L["lib/predictions.ts"]
  L --> D["lib/database.ts"]
  A --> AU["lib/auth.ts"]
```

## Essayer
```bash
git clone https://github.com/midudev/la-velada-web-oficial.git
pnpm install
pnpm run start
```

## Coût et pièges
L'authentification demande une application Twitch ; la base distante nécessite un projet Astro Studio.

## Ce que ce n'est pas
Pas un gabarit générique d'événement : le contenu est spécifique à La Velada.

## Alternatives
non documenté

## Pour toi
À ignorer : site événementiel, utile tout au plus comme exemple de projet Astro.

