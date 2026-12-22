---
schema: 1
depot: appwrite/website
source_readme_sha: ed19d769d24bbed4
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, archivé]
verdict: ignorer
---

# appwrite/website

> **Code SvelteKit du site appwrite.io, accueil et documentation, pour les contributeurs d'Appwrite.**

## Le problème
Une entreprise doit publier et maintenir son site vitrine et sa documentation. Ce dépôt est celui d'Appwrite, pas un modèle générique.

## Ce que ça fait vraiment
Sert la page d'accueil, la documentation et, selon le README, un futur blog. Les pages de `src/routes` sont alimentées par du contenu Markdoc, compilé par Vite, puis servi par `server/main.js`. Le déploiement passe par Docker, un chart Helm et Terraform. Le dépôt est archivé.

## Comment c'est branché
```mermaid
flowchart TD
  MD["src/markdoc et src/partials"] --> ROUTES["src/routes"]
  LIB["src/lib"] --> ROUTES
  VITE["vite.config.ts"] --> ROUTES
  ROUTES --> SRV["server/main.js"]
  DOCK["Dockerfile"] --> SRV
  HELM["deploy/website"] --> DOCK
  TF["terraform/"] --> HELM
```

## Essayer
```bash
bun install
bun run dev
```

## Coût et pièges
Il faut Bun et un fichier `.env` créé d'après `.env.example`. Aucune licence déclarée, donc réutilisation non autorisée par défaut.

## Ce que ce n'est pas
Ce n'est pas Appwrite le backend, seulement son site. Le dépôt est archivé : rien n'y évoluera.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est le site archivé d'un éditeur, sans licence, sans usage data ou IA.

