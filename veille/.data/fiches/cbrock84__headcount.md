---
schema: 1
depot: cbrock84/headcount
source_readme_sha: be0a0b14077bfe74
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# cbrock84/headcount

> **Skills d'agents organisés en départements d'entreprise, installables séparément comme plugins.**

## Le problème
Un agent généraliste répond sans cadre métier ni contexte de l'entreprise. Charger tous les skills encombre le contexte.

## Ce que ça fait vraiment
16 départements et 173 skills, un plugin par département, avec une charte d'agent chacun. Un profil d'entreprise écrit une fois est lu par tous. `evals/triggers` teste le déclenchement et `scripts/` génère les marketplaces et la documentation.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["sources/"] --> PLG["plugins/"]
  AG[".claude/agents"] --> TR["evals/triggers"]
  PLG --> TR
  TR --> RES["evals/results"]
  PLG --> SCR["scripts/build-listing.py"]
  SCR --> MP[".claude-plugin/marketplace.json"]
```

## Essayer
```bash
# commandes à saisir dans Claude Code
/plugin marketplace add cbrock84/headcount
/plugin install security@headcount
```

## Coût et pièges
Il faut un outil hôte (Claude Code, Codex, Copilot, Cursor ou Gemini). Selon le README, les 16 départements chargent environ 17 500 tokens d'emblée.

## Ce que ce n'est pas
Pas un logiciel autonome : ce sont des instructions. Les évaluations viennent de l'auteur, sur peu de critères, et les étapes Copilot, Cursor et Gemini n'ont pas été testées de bout en bout.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour les skills techniques et sécurité, à lire avant installation car aucune licence n'est relevée.

