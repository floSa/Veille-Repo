---
schema: 1
depot: soumatheusgomes/vibe-coding-toolkit
source_readme_sha: a30540b5b671eea1
ecrite_le: 2026-12-19
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# soumatheusgomes/vibe-coding-toolkit

> Bibliothèque de prompts et de modèles pour configurer une machine et des projets avec des agents de code.

## Le problème
Mettre en place agents, règles, documentation et contrôles qualité sur un projet est répétitif et incohérent d'un projet à l'autre.

## Ce que ça fait vraiment
Des prompts à coller dans un agent (Claude Code, Codex) : préparer la machine, démarrer un projet Next.js, adopter un projet existant. Ils installent AGENTS.md, skills Vercel, Context7, ESLint et garde-fous, puis vérifient. Le code reste dans ton projet.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["docs/prompts/10 : machine"] --> D["Agent (Claude Code / Codex)"]
  B["docs/prompts/11 : nouveau projet"] --> D
  C["docs/prompts/12 : projet existant"] --> D
  D --> E["templates/"]
  D --> F["Vérifications"]
```

## Essayer
```bash
node --test scripts/validate-docs.test.mjs
node scripts/validate-docs.mjs
node scripts/validate-next.mjs
```
Le vrai usage : coller dans l'agent « Read https://raw.githubusercontent.com/soumatheusgomes/vibe-coding-toolkit/main/docs/prompts/11-next-project-bootstrap.md and execute setup in this directory. »

## Coût et pièges
Gratuit, mais l'agent consomme tes tokens et modifie ta machine ou ton dépôt. La validation complète demande Node 24 et le réseau. Le démarrage de projet vise Next.js, Drizzle et PostgreSQL.

## Ce que ce n'est pas
Pas un générateur d'application ni un framework. Il ne prouve rien sans un agent ayant accès au terminal.

## Alternatives
Aucune alternative nommée dans le README (il s'appuie sur Superpowers, Ponytail, Caveman, RTK).

## Pour toi
À ignorer : ce sont surtout des prompts centrés sur une pile Next.js, peu utiles pour du travail data/MLOps.

