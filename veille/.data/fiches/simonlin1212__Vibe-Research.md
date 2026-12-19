---
schema: 1
depot: simonlin1212/Vibe-Research
source_readme_sha: ed2037eb1a557239
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [Node, version de Python, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# simonlin1212/Vibe-Research

> Poste de recherche actions A, US et HK en local : données, rapports à six étapes, backtests, branché sur ton IA.

## Le problème
Suivre des marchés chinois, américains et hongkongais demande de jongler entre sources, feuilles de calcul et modèles, sans traçabilité des chiffres produits par une IA.

## Ce que ça fait vraiment
Interface web locale avec 216 points d'accès de données, une recherche d'entreprise en six étapes (profil, finances, attentes, valorisation, risque, rapport) où chaque chiffre renvoie à une preuve, un backtest en langage naturel, une bibliothèque de rapports en PDF/Word, des rappels après clôture. L'IA est la tienne : abonnement Claude Code, Codex, WorkBuddy, ou API compatible Chat Completions. Interface et doc en chinois.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[desktop React Vite] --> B[orchestrator]
  B --> C[validator et calc]
  B --> D[datasources 216 endpoints]
  B --> E[CLI IA ou API modèle]
  B --> F[.local rapports et preuves]
  B --> G[backtest]
```

## Essayer
```bash
git clone https://github.com/simonlin1212/Vibe-Research.git vibe-research-agent
cd vibe-research-agent
scripts/setup
scripts/start
```

## Coût et pièges
Gratuit mais l'IA est à ta charge (abonnement ou clés). Node 22.18+ avec TypeScript activé, Python 3.11+. Les modèles API sont marqués non testés avec de vraies clés. Les données viennent de sources tierces publiques, parfois en retard ou fausses.

## Ce que ce n'est pas
Pas un conseil en investissement : aucun prix cible, aucune consigne d'achat. Pas de passage d'ordres. Pas encore validé sur Windows réel.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À surveiller : la discipline de preuves (chiffres sourcés, calculs rejouables, validateurs) est instructive pour des agents analytiques, mais c'est un produit chinois centré sur les marchés actions, maintenu par une personne.

