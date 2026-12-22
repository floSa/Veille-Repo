---
schema: 1
depot: bluzky/salad_ui
source_readme_sha: 9d36599f87c8dd16
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# bluzky/salad_ui

> Composants Phoenix LiveView inspirés de shadcn, pour développeurs Elixir.

## Le problème
Recréer dialogues, menus et tableaux accessibles dans chaque application LiveView prend du temps.

## Ce que ça fait vraiment
Il propose les composants soit comme bibliothèque prête à importer, soit copiés dans le projet pour les modifier. Des tâches mix configurent Tailwind, les couleurs et le JavaScript. Un storybook les présente.

## Comment c'est branché
```mermaid
flowchart TD
  SUI["salad_ui.ex"] --> COMP["lib/salad_ui"]
  SET["salad.setup"] --> PATCH["js et tailwind patchers"]
  INST["salad.install"] --> PATCH
  INST --> COMP
  STORY["storybook"] --> COMP
  TEST["test/salad_ui"] --> COMP
```

## Essayer
```bash
mix salad.setup
mix salad.install --prefix MyUI --color-scheme slate
cd storybook
mix phx.server
```

## Coût et pièges
Gratuit, MIT. Il faut Elixir et Phoenix. La version 1.0 est en bêta et les composants v1 ne sont pas entièrement testés, d'après l'auteur, qui manque de temps.

## Ce que ce n'est pas
Ce n'est pas un portage complet de shadcn : carrousel, combobox, tiroir et saisie OTP manquent.

## Alternatives
- shadcn/ui : l'original, si le front est en React.

## Pour toi
À ignorer sans projet Phoenix : bêta et interface Elixir hors de la pile data habituelle.

