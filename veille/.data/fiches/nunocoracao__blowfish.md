---
schema: 1
depot: nunocoracao/blowfish
source_readme_sha: 34e9b0183948e2f5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# nunocoracao/blowfish

> **Thème Hugo riche en shortcodes, pour qui publie un blog ou un site statique.**

## Le problème
Monter un site statique lisible demande de coder mise en page, recherche, mode sombre et multilingue.
Les thèmes minimalistes laissent ces briques à écrire.

## Ce que ça fait vraiment
Des gabarits Hugo stylés en Tailwind CSS 4, pilotés par des fichiers TOML.
Recherche côté client avec Fuse.js, Mermaid, Chart.js, KaTeX, plus de 40 shortcodes.
Vues et « j'aime » via Firebase, en option.
Une skill permet à un agent de code d'installer et de configurer le thème.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["config/_default/hugo.toml"] --> lay["layouts/_default/baseof.html"]
  lay --> part["layouts/partials/"]
  lay --> short["layouts/shortcodes/"]
  i18n["i18n/"] --> part
  ex["exampleSite/content/"] --> lay
  plug[".claude-plugin/marketplace.json"] --> ex
```

## Essayer
```bash
npm i -g blowfish-tools
blowfish-tools new mynewsite
```

## Coût et pièges
Gratuit ; il faut Hugo, Git et Node.js (ou Go pour les modules Hugo).
Passer de v2 à v3 en module Hugo demande de changer le chemin d'import.

## Ce que ce n'est pas
Ce n'est pas un générateur de site : Hugo fait le travail.
Ce n'est pas un CMS, le contenu reste en fichiers.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu veux un blog technique avec formules et diagrammes sans coder de front : KaTeX, Mermaid et les graphiques sont déjà intégrés.

