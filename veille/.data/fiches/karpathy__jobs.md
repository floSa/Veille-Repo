---
schema: 1
depot: karpathy/jobs
source_readme_sha: d97328d3e15f5f13
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [clé d'API, version de Python]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# karpathy/jobs

> **Visualiseur** des métiers américains, avec notation par LLM de leur exposition à l'IA.

## Le problème
Les données du Bureau of Labor Statistics sont riches mais difficiles à explorer et à croiser avec ses propres critères.

## Ce que ça fait vraiment
Récupère les 342 fiches métiers, les convertit en Markdown et CSV.
Fait noter chaque métier par un LLM selon un barème modifiable.
Affiche un treemap : surface selon l'emploi, couleur selon salaire, croissance, diplôme ou exposition.

## Comment c'est branché
```mermaid
flowchart TD
  A["scrape.py"] --> E["process.py"]
  E --> G["make_csv.py"]
  E --> I["score.py"]
  I --> J["scores.json"]
  G --> M["build_site_data.py"]
  J --> M
  M --> O["site/index.html"]
```

## Essayer
```bash
uv sync
uv run playwright install chromium
uv run python score.py
uv run python build_site_data.py
cd site && python -m http.server 8000
```

## Coût et pièges
Clé OpenRouter à ta charge. Le scraping exige un navigateur visible, le BLS bloquant les robots.
Aucune licence : ne pas réutiliser le code sans accord.

## Ce que ce n'est pas
Ni une étude économique ni une prévision de disparition d'emplois, dit l'auteur.
Les notes sont des estimations de LLM, sans validation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : modèle court et clair d'un pipeline de notation par LLM, bon à lire pour s'en inspirer.

