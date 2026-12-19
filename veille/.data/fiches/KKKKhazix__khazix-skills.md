---
schema: 1
depot: KKKKhazix/khazix-skills
source_readme_sha: e83f5a67c756a62e
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# KKKKhazix/khazix-skills

> Sept skills d'agent open source, README en chinois : multi-modèles, objectifs, nettoyage disque, recherche.

## Le problème
Un agent seul écrit, relit et valide son propre travail, et reçoit des objectifs flous qui le font dériver pendant des heures.

## Ce que ça fait vraiment
Sept skills : agent-cast (appelle d'autres agents installés, comme Codex ou Gemini CLI, pour avis, revue ou travail isolé), leader (transforme une idée floue en cahier des charges pour `/goal`), storage-analyzer (scan disque avec rapport HTML à trois niveaux), aihot (actualités IA d'aihot.news sans clé d'API), neat-freak (aligne docs, CLAUDE.md et mémoire), hv-analysis (rapport de recherche en PDF), khazix-writer (style d'écriture personnel).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  H["Agent hôte (Claude Code, Codex)"] --> SK["skills du dépôt"]
  SK --> AC["agent-cast"]
  AC --> O["autres agents (Gemini CLI, Codex...)"]
  SK --> L["leader"]
  L --> G["/goal"]
  SK --> SA["storage-analyzer"]
```

## Essayer
```bash
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills
```

## Coût et pièges
Gratuit. agent-cast demande Python 3.9 ou plus, et les CLI des autres agents installées et connectées (leurs abonnements restent à ta charge). Le catalogue ne déclare pas de licence ; le README dit MIT, mais l'identité du catalogue fait foi.

## Ce que ce n'est pas
Ce n'est pas un outil autonome : il faut un agent qui lit les skills. agent-cast n'est pas une isolation forte : à ne pas utiliser sur du code inconnu. Doc en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : leader et agent-cast sont des idées utiles pour cadrer des tâches agent longues, mais l'ensemble est personnel et la licence est à confirmer.

