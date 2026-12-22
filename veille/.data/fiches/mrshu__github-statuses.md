---
schema: 1
depot: mrshu/github-statuses
source_readme_sha: dc0826194ca7e0d6
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# mrshu/github-statuses

> Page de statut historique de GitHub reconstituée, pour suivre disponibilité et incidents par service.

## Le problème
La page de statut officielle ne donne pas de vue historique claire du taux de disponibilité.

## Ce que ça fait vraiment
Extrait les incidents du flux Atom en JSONL et CSV, avec chronologies et fenêtres d'indisponibilité.
Comble les composants manquants avec GLiNER2 (précision 0,950, rappel 0,883 sur 447 incidents).
Un site statique affiche les résultats, mis à jour par GitHub Actions.

## Comment c'est branché
```mermaid
flowchart TD
  ATOM["github-status-history.atom"] --> EXT["extract_incidents.py"]
  EXT --> INC["parsed/incidents.jsonl"]
  EXT --> SEG["parsed/segments.csv"]
  EXT --> DWN["parsed/downtime_windows.csv"]
  INC --> APP["site/app.js"]
  APP --> HTML["site/index.html"]
```

## Essayer
```bash
uv venv --python 3.13
uv sync
uv run python scripts/extract_incidents.py --out out
python -m http.server 8000
```

## Coût et pièges
Python 3.11 à 3.13 seulement, à cause d'`onnxruntime`. Voir le site ne demande aucune dépendance.

## Ce que ce n'est pas
Ce n'est pas une source officielle ni une mesure directe : tout dérive des annonces d'incidents. Le rappel est faible sur la catégorie Issues (0,286).

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : bon exemple de pipeline léger combinant règles et extraction par modèle, avec une évaluation chiffrée.

