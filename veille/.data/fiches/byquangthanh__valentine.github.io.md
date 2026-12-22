---
schema: 1
depot: byquangthanh/valentine.github.io
source_readme_sha: 96c00a93618cbfce
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# byquangthanh/valentine.github.io

> **Page web ludique** pour demander à quelqu'un d'être son Valentin.

## Le problème
Vouloir poser la question de façon amusante plutôt que par message.

## Ce que ça fait vraiment
Site statique HTML, CSS et JavaScript, une page par étape du rendez-vous.
Le bouton « No » réagit de façon surprenante.
La dernière page joue `congratulations.mp3`.

## Comment c'est branché
```mermaid
flowchart TD
  A["index.html"] --> B["food.html"]
  B --> C["activities.html"]
  C --> D["date.html"]
  D --> E["lastpage.html"]
  E --> F["thankyou.html"]
  G["congratulations.mp3"] --> F
```

## Essayer
Aucune commande documentée : visiter https://byquangthanh.github.io/valentine.github.io/.

## Coût et pièges
Gratuit. Sans licence, la réutilisation n'est pas autorisée par défaut.

## Ce que ce n'est pas
Ce n'est pas un outil réutilisable ou configurable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est une plaisanterie sans intérêt technique.

