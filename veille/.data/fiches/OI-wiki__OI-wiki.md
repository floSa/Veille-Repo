---
schema: 1
depot: OI-wiki/OI-wiki
source_readme_sha: 8f1aa5870e462d14
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# OI-wiki/OI-wiki

> **Wiki communautaire** en chinois sur la programmation compétitive, pour débutants et concurrents.

## Le problème
Les cours d'algorithmique de concours sont dispersés et sans progression.

## Ce que ça fait vraiment
Range des pages Markdown par thème : mathématiques, structures de données, graphes, programmation dynamique.
MkDocs en fait un site statique.
Des scripts installent le thème, retraitent le HTML et contrôlent le contenu.

## Comment c'est branché
```mermaid
flowchart TD
  D["docs"] --> M["mkdocs.yml"]
  P["scripts/pre-build"] --> M
  H["hooks/on_env.py"] --> M
  C["scripts/checker"] --> M
  M --> O["scripts/post-build"]
  L["scripts/linter"] --> T["test/linter"]
```

## Essayer
```bash
git clone https://github.com/OI-wiki/OI-wiki.git --depth=1
cd OI-wiki
pip install uv
uv sync --index-url https://pypi.tuna.tsinghua.edu.cn/simple/
uv run mkdocs serve -v
```

## Coût et pièges
Lecture gratuite en ligne ; en local, Python, uv et un thème à installer.
Le README annonce un partage à l'identique avec attribution, mais GitHub ne détecte aucune licence.

## Ce que ce n'est pas
Pas en français ni en anglais, et pas un cours d'ingénierie logicielle.
Des pages restent incomplètes selon l'équipe.

## Alternatives
- CTF Wiki : projet inspirateur, orienté sécurité.

## Pour toi
À surveiller : référence pour un algorithme précis, mais la langue limite l'usage quotidien.

