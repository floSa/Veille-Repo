---
schema: 1
depot: mingw-w64/mingw-w64.github.io
source_readme_sha: cb701c3e00e3ee07
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# mingw-w64/mingw-w64.github.io

> Sources du site de documentation de la chaîne de compilation mingw-w64 pour Windows.

## Le problème
La documentation d'un compilateur communautaire doit pouvoir être corrigée par tous et publiée sans manipulation.

## Ce que ça fait vraiment
Des pages Markdown (prise en main, systèmes de build, outils) sont compilées en site statique avec zensical. Chaque commit sur la branche `source` déclenche la publication sur GitHub Pages.

## Comment c'est branché
```mermaid
flowchart TD
  PY["pyproject.toml"] --> CFG["mkdocs.yml"]
  CFG --> IDX["web/index.md"]
  IDX --> MSYS["getting-started/msys2.md"]
  IDX --> CMAKE["build-systems/cmake.md"]
  CFG --> CSS["extra.css"]
  FONT["fonts/build.sh"] --> CSS
```

## Essayer
```bash
uv run zensical serve
```

## Coût et pièges
Gratuit. Le Markdown compris par zensical diffère un peu de celui de GitHub : vérifier le rendu publié.

## Ce que ce n'est pas
Ce n'est pas le compilateur mingw-w64, seulement son site.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utile seulement pour contribuer à cette documentation.

