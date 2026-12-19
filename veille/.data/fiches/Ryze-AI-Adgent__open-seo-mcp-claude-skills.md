---
schema: 1
depot: Ryze-AI-Adgent/open-seo-mcp-claude-skills
source_readme_sha: 425bb3e45b0aa383
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# Ryze-AI-Adgent/open-seo-mcp-claude-skills

> Huit skills SEO pour Claude, qui exploitent Search Console et GA4 via un connecteur MCP hébergé par Ryze.

## Le problème
Les audits SEO s'appuient sur des estimations de scraping, ou sur des outils tiers chers, plutôt que sur tes positions et ton trafic réels.

## Ce que ça fait vraiment
Huit skills Markdown : audit de site, recherche de mots-clés, suivi de positions, écart concurrent, backlinks, visibilité IA, brief de contenu, SEO contre pub. Ils fonctionnent seuls sur des exports Search Console. Avec le connecteur MCP de Ryze, ils lisent Search Console, GA4 et Google Ads, ainsi que DataForSEO pour les concurrents.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  C["Claude"] --> SK["Skills seo-audit, keyword-research..."]
  SK --> MCP["Connecteur MCP Ryze"]
  MCP --> GSC["Search Console et GA4"]
  MCP --> ADS["Google Ads"]
  MCP --> DFS["DataForSEO"]
```

## Essayer
```bash
claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp
claude plugin marketplace add Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills
claude plugin install open-seo-mcp-skills@ryze-open-seo
```

## Coût et pièges
Skills en MIT, mais les outils en direct exigent un plan ou un essai Ryze. Tes comptes Google (et publicitaires) passent par un service tiers.

## Ce que ce n'est pas
Pas un outil entièrement gratuit ni autonome : le README valorise le dépôt, mais l'intérêt dépend du service payant de l'éditeur. Les tableaux comparatifs sont de l'éditeur.

## Alternatives
Aucune alternative nommée dans le README (il cite Ahrefs, Semrush comme sources connectables, pas comme dépôts).

## Pour toi
À ignorer : peu lié à l'IA, et la valeur réelle passe par un SaaS payant qui lit tes données Google.

