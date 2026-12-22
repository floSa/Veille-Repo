---
schema: 1
depot: thoughtbot/guides
source_readme_sha: 03fa84c85201d4bf
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# thoughtbot/guides

> **Guides de pratiques** de l'agence thoughtbot, pour travailler et coder en équipe.

## Le problème
Sans conventions écrites, chaque revue de code rouvre les mêmes débats.

## Ce que ça fait vraiment
Un dossier par sujet : revue de code, sécurité, données, production, langages, frameworks.
Vocabulaire fixé : « Avoid », « Don't », « Prefer », « Use ».
Couvre notamment Python, SQL, Postgres et Git, plus des règles d'IA pour Rails.

## Comment c'est branché
```mermaid
flowchart TD
  RM["README.md"] --> PY["python/README.md"]
  RM --> CR["code-review/README.md"]
  RM --> SE["security/README.md"]
  RM --> PD["production-checklist.md"]
  RM --> RL["rails/README.md"]
  RL --> AI["rails/ai-rules/CLAUDE.md"]
```

## Essayer
Aucune commande : lecture directe sur GitHub.

## Coût et pièges
Gratuit. Aucune licence déclarée ; noms et logos sont des marques.

## Ce que ce n'est pas
Pas un standard universel ni un linter. Fort accent Ruby et mobile.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : les guides de revue de code et de Python peuvent inspirer les règles d'équipe ou d'agent.

