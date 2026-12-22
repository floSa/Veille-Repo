---
schema: 1
depot: firecrawl/open-lovable
source_readme_sha: bdf15793411d02d8
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# firecrawl/open-lovable

> **Application d'exemple** qui génère des interfaces React par conversation, pour développeurs curieux.

## Le problème
Prototyper une page ou recréer un site existant prend du temps de mise en place.
Les services clés en main enferment dans leur plateforme.

## Ce que ça fait vraiment
On décrit un site ou on en clone un via Firecrawl.
Les routes `app/api` scrapent la page, appellent un fournisseur de modèle (Gemini, Anthropic, OpenAI, Groq).
Le code produit est appliqué dans un bac à sable Vercel ou E2B, affiché en aperçu.

## Comment c'est branché
```mermaid
flowchart TD
  G["app/generation/page.tsx"] --> S["scrape-website/route.ts"]
  G --> A["generate-ai-code-stream/route.ts"]
  A --> P["provider-manager.ts"]
  G --> B["apply-ai-code-stream/route.ts"]
  B --> M["sandbox-manager.ts"]
  M --> V["SandboxPreview.tsx"]
```

## Essayer
```bash
git clone https://github.com/firecrawl/open-lovable.git
cd open-lovable
pnpm install
pnpm dev
```

## Coût et pièges
Clé Firecrawl obligatoire, plus un modèle et un bac à sable Vercel ou E2B : plusieurs comptes et factures.

## Ce que ce n'est pas
Pas un produit : le README le présente comme une application d'exemple et renvoie vers Lovable.dev pour une solution complète.
Rien n'est local.

## Alternatives
- Lovable.dev : service cloud complet, cité par le README.

## Pour toi
À surveiller comme référence de code pour enchaîner scraping, génération et exécution en bac à sable, pas comme outil de travail.

