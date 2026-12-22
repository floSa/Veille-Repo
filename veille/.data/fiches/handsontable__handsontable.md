---
schema: 1
depot: handsontable/handsontable
source_readme_sha: 481b8e4688e9c0d8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: surveiller
---

# handsontable/handsontable

> **Grille de données JavaScript** façon tableur pour saisie et édition dans des applications web.

## Le problème
Offrir une saisie de type Excel dans le navigateur est long à développer.

## Ce que ça fait vraiment
Tri, filtres, validation, 400 formules via HyperFormula, virtualisation, export Excel et copier-coller.
Adaptateurs React, Angular et Vue 3.
Fournit aussi des ressources pour assistants de code, dont un serveur MCP de documentation.

## Comment c'est branché
```mermaid
flowchart TD
  C["handsontable/src"] --> R["react-wrapper"]
  C --> A["angular-wrapper"]
  C --> V["vue3"]
  B["handsontable/.config"] --> C
  C --> E["tests/e2e"]
  C --> D["docs/content"]
```

## Essayer
```bash
npm install handsontable
claude mcp add --transport http handsontable-docs https://docs-assistant.handsontable.com/mcp
```

## Coût et pièges
La clé `non-commercial-and-evaluation` couvre l'évaluation et le non commercial ; l'usage commercial demande une licence payante.

## Ce que ce n'est pas
Pas un tableur complet ni un logiciel libre au sens classique.
Pas un composant Python.

## Alternatives
non documenté

## Pour toi
À surveiller : pratique pour une interface d'annotation ou de correction de données, mais le coût commercial pèse.

