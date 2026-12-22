---
schema: 1
depot: Evavic44/portfolio-ideas
source_readme_sha: 48bb53bde20f02e9
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Evavic44/portfolio-ideas

> **Liste communautaire** de portfolios de développeurs avec captures, liens et technologies.

## Le problème
Au moment de faire son portfolio, on manque d'exemples concrets et on ne sait pas avec quelle pile les sites admirés sont construits.

## Ce que ça fait vraiment
Un tableau recense auteur, capture, adresse, dépôt quand il est public et technologies employées. Les contributions arrivent par pull request. D'après l'arborescence, le site de documentation est construit avec VitePress et déployé par GitHub Actions.

## Comment c'est branché
Schéma simplifié à partir du diagramme fourni.
```mermaid
flowchart TD
  C["Contributeur"] --> R["Dépôt GitHub"]
  R --> D["docs/"]
  V["docs/.vitepress"] --> P["package.json"]
  D --> P
  W[".github/workflows"] --> P
  P --> S["Site statique"]
```

## Essayer
Aucune commande documentée : le README se lit directement.

## Coût et pièges
Gratuit. Une partie des liens et captures peut être périmée, la liste dépend des contributions.

## Ce que ce n'est pas
Ce n'est pas un modèle à cloner ni un générateur de portfolio. La licence MIT du dépôt ne couvre pas forcément les sites cités. Beaucoup n'ont pas de code public.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Inspiration pour ton portfolio seulement, orientée développement web et peu vers des profils data ou ML.

