---
schema: 1
depot: jundizhou/easy-stock
source_readme_sha: 45156e1383a26941
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique]
verdict: ignorer
---

# jundizhou/easy-stock

> Poste de travail d'investissement pour actions chinoises, qui mêle données de marché et analyses par IA.

## Le problème
Les terminaux boursiers affichent prix et volumes, mais pas la structure du marché ni les preuves derrière une décision.

## Ce que ça fait vraiment
Agrège cotations, thèmes, limites hautes et actualités de sources chinoises. Fournit une recherche par action à plusieurs niveaux, une inspection de portefeuille notée sur quatre axes, une optimisation proposée, et une synthèse automatique d'avis d'auteurs. Données et historiques restent en local.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Sources de marché"] --> B["API locale Go"]
  B --> C["Services de domaine"]
  C --> D["SQLite"]
  B --> E["Agent Hermes / Codex"]
  E --> F["Interface React (Electron)"]
```

## Essayer
Installeur depuis les GitHub Releases : aucune commande documentée dans l'extrait ; renvoi vers le guide d'utilisation et la documentation développeur.

## Coût et pièges
Clé d'API d'un fournisseur de modèle (OpenAI, DeepSeek, Qwen, Moonshot, Anthropic) à ta charge. Licence PolyForm Noncommercial : toute exploitation commerciale est interdite sans accord. Le README précise que ce n'est pas un conseil en investissement.

## Ce que ce n'est pas
Ni logiciel libre au sens OSI, ni robot de trading : il n'achète rien. Centré sur le marché A-share chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : sujet financier chinois, licence non commerciale et mainteneur unique ; seule l'architecture agent plus SQLite offre un peu à étudier.

