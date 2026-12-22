---
schema: 1
depot: ArtifexSoftware/mupdf
source_readme_sha: 7c84deefa852ec45
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# ArtifexSoftware/mupdf

> **Moteur C** de lecture et conversion de PDF, XPS et livres électroniques.

## Le problème
Extraire, afficher ou convertir des documents PDF demande un moteur de rendu fiable et léger.

## Ce que ça fait vraiment
Noyau de rendu dans `source/fitz/`, avec parseurs PDF, HTML et XPS.
API C publiée dans `include/mupdf/`.
Outils en ligne de commande dans `source/tools/`, dont `mutool`.
Liaisons Java, version web et visionneuse OpenGL.

## Comment c'est branché
```mermaid
flowchart TD
  TOOLS["source/tools/"] --> INC["include/mupdf/"]
  INC --> FITZ["source/fitz/"]
  PDF["source/pdf/"] --> FITZ
  HTML["source/html/"] --> FITZ
  RES["resources/fonts/"] --> FITZ
  WASM["platform/wasm/"] --> INC
```

## Essayer
```bash
# Aucune commande dans le README : voir
# https://mupdf.readthedocs.io/en/latest/guide/install.html
```

## Coût et pièges
AGPL-3.0 : même un service en ligne oblige à publier les sources, sinon licence commerciale payante chez Artifex.
Compilation depuis les sources d'après la documentation externe.

## Ce que ce n'est pas
Pas un outil d'OCR ni d'extraction structurée pour RAG à lui seul, d'après le README.
Pas permissif : à vérifier avant tout produit fermé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : brique solide pour l'ingestion de PDF dans un pipeline, à condition d'accepter l'AGPL.

