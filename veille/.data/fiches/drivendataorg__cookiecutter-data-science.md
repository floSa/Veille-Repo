---
schema: 1
depot: drivendataorg/cookiecutter-data-science
source_readme_sha: dc3c0c354ea2fdaa
ecrite_le: 2026-12-22
nature: outil
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: adopter
---

# drivendataorg/cookiecutter-data-science

> **Générateur d'arborescence de projet data science**, pour partager un travail reproductible.

## Le problème
Chaque projet invente son organisation : données, notebooks et code se mélangent et se relisent mal.

## Ce que ça fait vraiment
La commande `ccds` pose des questions puis génère `data/` (raw, interim, processed), `notebooks/`, `models/`, `reports/` et un module avec `dataset.py`, `features.py`, `train.py`, `predict.py`.
Ajoute Makefile, `pyproject.toml` et documentation mkdocs.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["ccds/__main__.py"] --> CJ["ccds.json"]
  CJ --> PRE["hooks/pre_prompt.py"]
  PRE --> POST["hooks/post_gen_project.py"]
  POST --> DATA["data/"]
  POST --> MOD["modeling/"]
  TEST["tests/test_creation.py"] --> MAIN
```

## Essayer
```bash
pipx install cookiecutter-data-science
ccds
```

## Coût et pièges
Gratuit, Python 3.9+. La v2 remplace la commande `cookiecutter` par `ccds`.
L'ancien modèle reste accessible avec `-c v1`.

## Ce que ce n'est pas
Ce n'est ni un orchestrateur de pipeline ni un outil de versionnement des données.
Il pose la structure, la discipline reste à toi.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter : un gabarit partagé et sans dépendance à l'exécution, qui facilite la reprise de tes projets data.

