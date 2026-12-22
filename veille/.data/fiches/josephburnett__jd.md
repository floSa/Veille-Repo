---
schema: 1
depot: josephburnett/jd
source_readme_sha: fd36f514bd7413ac
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# josephburnett/jd

> Outil CLI et bibliothèque Go comparant et patchant des documents JSON et YAML.

## Le problème
Un diff textuel de JSON noie les vrais changements dans l'ordre et la mise en forme.

## Ce que ça fait vraiment
Diff structurel avec LCS sur les listes, et options par chemin (ensemble, précision, champs ignorés).
Applique et convertit les formats jd, JSON Patch (RFC 6902) et Merge Patch (RFC 7386).
S'intègre à git, GitHub Actions, et offre une interface web.

## Comment c'est branché
```mermaid
flowchart TD
  M["v2/jd/main.go"] --> N["node.go"]
  M --> O["options.go"]
  N --> D["diff.go"]
  D --> L["lcs.go"]
  M --> S["web/serve"]
  SP["spec/"] -.-> D
```

## Essayer
```bash
go install github.com/josephburnett/jd/v2/jd@latest
jd a.json b.json
jd -set a.json b.json
jd -yaml a.yaml b.yaml
```

## Coût et pièges
Gratuit. JSON Patch n'est pris en charge qu'en partie. Utiliser la v2 pour la bibliothèque.

## Ce que ce n'est pas
`setkeys` identifie des objets, il n'ignore pas les autres champs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter pour comparer des configurations, manifestes Kubernetes ou sorties de modèles en JSON.

