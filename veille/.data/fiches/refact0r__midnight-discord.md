---
schema: 1
depot: refact0r/midnight-discord
source_readme_sha: ce9787965312ad7a
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# refact0r/midnight-discord

> **Thème sombre** et personnalisable pour Discord, à charger dans un client acceptant les thèmes CSS.

## Le problème
L'apparence par défaut de Discord ne se règle pas finement.

## Ce que ça fait vraiment
Une feuille CSS modulaire, assemblée depuis `src/` par un script de développement.
Des variantes (flavors) sont des préréglages de variables, et le CSS compilé est hébergé sur GitHub Pages.
On ajuste les variables dans le quickCSS.

## Comment c'est branché
```mermaid
flowchart TD
  src["src/ modules CSS"] --> dev["scripts/dev.js"]
  dev --> build["build/midnight.css"]
  themes["themes/midnight.theme.css"] --> client["Client Discord"]
  flav["themes/flavors/"] --> client
  build --> pages["GitHub Pages"]
  pages --> client
```

## Essayer
Aucune commande documentée : ajouter `https://refact0r.github.io/midnight-discord/build/midnight.css` aux liens de thème.

## Coût et pièges
Gratuit. Il faut un client qui charge des thèmes, ce que le client officiel ne fait pas, et cela peut contrevenir aux conditions de Discord.

## Ce que ce n'est pas
Ce n'est pas un client ni un plugin : seulement du CSS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : personnalisation visuelle sans usage en data ou en IA.

