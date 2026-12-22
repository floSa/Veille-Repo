---
schema: 1
depot: g1eny0ung/hugo-theme-dream
source_readme_sha: 351600933b556222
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

# g1eny0ung/hugo-theme-dream

> Thème Hugo à grille de billets en mosaïque, pour blogs personnels sobres.

## Le problème
Créer une mise en page de blog soignée à partir de zéro prend du temps.

## Ce que ça fait vraiment
Affiche les billets en mosaïque et propose une page « À propos » retournable.
Gère les modes clair, sombre et Zen, centré sur la lecture.
Tailwind compile les styles ; une documentation Nextra accompagne le thème.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["config.toml"] --> BASE["layouts/_default/baseof.html"]
  BASE --> IDX["layouts/index.html"]
  BASE --> PART["layouts/partials"]
  TW["tailwind.config.js"] --> CSS["src/input.css"]
  CSS --> BASE
  JS["src/js/main.js"] --> BASE
```

## Essayer
Aucune commande documentée dans le README ; voir la documentation liée.

## Coût et pièges
Hugo à installer. La version actuelle est la v3 : les sites en v2 doivent suivre la branche et la doc v2.

## Ce que ce n'est pas
Ce n'est ni un générateur de site ni un hébergement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : un thème de blog, utile seulement si tu montes un blog technique avec Hugo.

