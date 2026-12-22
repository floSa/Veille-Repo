---
schema: 1
depot: dillonzq/LoveIt
source_readme_sha: 6fa4a5597356dfe1
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# dillonzq/LoveIt

> Thème de blog pour Hugo avec mode sombre, recherche, commentaires et formules mathématiques.

## Le problème
Un site Hugo nu demande d'écrire gabarits, recherche et mise en page. C'est long pour un simple blog technique.

## Ce que ça fait vraiment
Il fournit une mise en page adaptative, des recherches Lunr.js ou Algolia et plusieurs systèmes de commentaires. Des shortcodes affichent KaTeX, mermaid, ECharts, cartes et lecteurs audio. Il est multilingue, français compris, et gère plusieurs outils d'audience.

## Comment c'est branché
```mermaid
flowchart TD
  H["hugo.toml"] --> B["baseof.html"]
  B --> HM["home.html"]
  B --> S["single.html"]
  S --> SH["_shortcodes/mermaid.html"]
  E["exampleSite/content/posts"] --> S
```

## Essayer
```bash
hugo server --source=exampleSite
```

## Coût et pièges
Gratuit. Respecter la version de Hugo : 0.3.X vise 0.128 à 0.145, `master` est instable et demande 0.146.

## Ce que ce n'est pas
Ce n'est pas un générateur de site, c'est Hugo qui génère. Les commentaires et audiences dépendent de services externes.

## Alternatives
- LeaveIt : thème d'origine.
- KeepIt : variante voisine, à comparer selon le style voulu.

## Pour toi
À ignorer sauf si vous lancez un blog technique Hugo, où KaTeX et mermaid serviraient.

