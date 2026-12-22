---
schema: 1
depot: open-knowledge-format/open-knowledge-format
source_readme_sha: d7fbbc4e69dd0ff2
ecrite_le: 2026-12-22
nature: doc
deploiement: pip
prerequis: [clé d'API, version de Python, compte à créer]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: surveiller
---

# open-knowledge-format/open-knowledge-format

> **Format Markdown à front matter YAML pour décrire des connaissances lisibles par humains et agents.**

## Le problème
Les métadonnées de catalogues de données sont enfermées dans des services propriétaires, mal lisibles par un agent.

## Ce que ça fait vraiment
Spécifie (v0.3) des dossiers de fichiers Markdown avec provenance, vérification, fraîcheur et calculs attestés.
Fournit un agent de référence qui produit ces dossiers depuis BigQuery et le web.
Génère une page HTML autonome en graphe, et deux compétences pour agents de code.

## Comment c'est branché
```mermaid
flowchart TD
  e["sources/bigquery.py"] --> d["agent.py"]
  g["tools/web_tools.py"] --> d
  d --> f["bundle/synthesizer.py"]
  f --> h["bundles/ga4"]
  a["SPEC.md"] --> b["okf-generate/scripts/validate.py"]
  h --> k["viewer/generator.py"]
```

## Essayer
```bash
python3.13 -m venv .venv
.venv/bin/pip install --index-url https://pypi.org/simple/ -e .[dev]
.venv/bin/python -m reference_agent visualize --bundle ./bundles/<name>
```

## Coût et pièges
L'agent de référence exige Gemini (clé ou Vertex AI) et un projet Google Cloud : les octets BigQuery lus te sont facturés. Le format seul ne coûte rien.

## Ce que ce n'est pas
Ce n'est pas un catalogue de données ni un moteur de requête. L'agent est une preuve de concept ; la spécification est encore en 0.x.

## Alternatives
- Apache Ossie : modèle sémantique, complémentaire selon le guide d'usage fourni.

## Pour toi
À surveiller et à essayer en petit : documenter des tables pour des agents est un vrai besoin data, mais le format est jeune.

