---
schema: 1
depot: panr/hugo-theme-terminal
source_readme_sha: 5c8ae411187525ab
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# panr/hugo-theme-terminal

> **Thème Hugo au style terminal rétro pour blogs personnels.**

## Le problème
Obtenir un blog sobre à l'allure de console demande du CSS sur mesure.
La coloration syntaxique cohérente aussi.

## Ce que ça fait vraiment
Des gabarits Hugo responsives, avec la police Fira Code.
Des palettes générées par Terminal.css et une coloration Chroma sur mesure.
Deux shortcodes, `image` et `code`.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["config.toml"] --> base["baseof.html"]
  base --> head["partials/header.html"]
  base --> foot["partials/footer.html"]
  idx["index.html"] --> base
  single["single.html"] --> base
  sc["shortcodes/"] --> single
```

## Essayer
```bash
git clone https://github.com/panr/hugo-theme-terminal.git themes/terminal
hugo server -t terminal
```

## Coût et pièges
Gratuit ; Hugo Extended 0.90 au minimum.
En module Hugo, la version est figée à la date de récupération.

## Ce que ce n'est pas
Ce n'est pas un générateur de site.
Le menu principal ne gère pas l'imbrication.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : choix purement esthétique pour un blog, sans enjeu technique.

