---
schema: 1
depot: xindoo/agentic-design-patterns
source_readme_sha: 3aff853e2a10982e
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# xindoo/agentic-design-patterns

> **Traduction chinoise du livre Agentic Design Patterns, pour concepteurs d'agents IA.**

## Le problème
Le livre sur les patrons d'agents est en anglais. Les lecteurs sinophones ont besoin d'une version structurée et cohérente.

## Ce que ça fait vraiment
Publie les 21 patrons (enchaînement de prompts, routage, réflexion, outils, mémoire, MCP, RAG, garde-fous, évaluation) et des annexes. Les textes originaux, traduits et bilingues vivent dans trois dossiers, avec glossaire et suivi. Un site Jekyll est en ligne.

## Comment c'est branché
```mermaid
flowchart TD
  orig["original"] --> chap["chapters"]
  orig --> bi["bilingual"]
  gl["glossary.md"] --> chap
  guide["translation-guide.md"] --> chap
  chap --> layout["_layouts/bilingual.html"]
  bi --> layout
```

## Essayer
Aucune commande d'exécution documentée : lire en ligne sur https://adp.xindoo.xyz/ .

## Coût et pièges
Gratuit, mais le README renvoie à la licence du livre original et aucune n'est déclarée : usage d'étude seulement. Le statut est contradictoire : « en attente de relecture » et « 32/32 relus ».

## Ce que ce n'est pas
Pas un framework d'agents ni l'œuvre originale. Dépôt de traduction, avec réserve explicite sur les droits d'auteur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Le sommaire est une bonne grille de relecture pour une architecture d'agents ; le dossier original te suffit si tu lis l'anglais.

