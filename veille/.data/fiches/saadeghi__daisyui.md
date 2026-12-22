---
schema: 1
depot: saadeghi/daisyui
source_readme_sha: dfc9ff3fd6422abc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# saadeghi/daisyui

> **Bibliothèque de composants** CSS en plugin Tailwind, pour développeurs web.

## Le problème
Avec Tailwind seul, chaque bouton ou modale demande une longue chaîne de classes à répéter.

## Ce que ça fait vraiment
Fournit des classes de composants, des utilitaires et des thèmes compilés en paquets npm et CDN.
La génération a lieu à la compilation, sans exécution de composants dans le navigateur.
Distribue aussi des skills et plugins pour éditeurs à assistant IA.

## Comment c'est branché
```mermaid
flowchart TD
  C["src/components/button.css"] --> P["functions/plugin.js"]
  TH["themes/light.css"] --> TP["themePlugin.js"]
  I["index.js"] --> P
  P --> TP
  B["build.js"] --> G["generatePlugins.js"]
  G --> D["bundle/daisyui.js"]
```

## Essayer
Aucune commande documentée dans le README : l'usage est décrit sur le site officiel.

## Coût et pièges
Bibliothèque gratuite, sous licence MIT, qui suppose Tailwind CSS. Le site propose aussi une boutique.

## Ce que ce n'est pas
Pas des composants React ou Vue avec logique : seulement du style. Sans Tailwind, l'intérêt principal disparaît.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : pour un prototype data, des outils comme une interface Python suffisent, et ceci ne sert qu'à un front web sur mesure.

