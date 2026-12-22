---
schema: 1
depot: coingaming/moon
source_readme_sha: 107087ffb3eb208f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# coingaming/moon

> **Design system de composants Elixir et Tailwind, pour les interfaces web en Phoenix.**

## Le problème
Sans bibliothèque commune, chaque écran réinvente ses composants.
La cohérence visuelle et l'écriture de droite à gauche se perdent.

## Ce que ça fait vraiment
Composants Surface UI stylés avec Tailwind, à l'approche « headless ».
Un site Phoenix dans `lib/moon_web` présente chaque composant.
`mix moon.gen.component` génère un composant et sa page ; des scripts TypeScript importent icônes et assets de Figma.

## Comment c'est branché
```mermaid
flowchart TD
  MIX["mix.exs"] --> MOON["lib/moon"]
  TASK["lib/mix"] --> TPL["priv/templates"]
  TPL --> MOON
  FIG["scripts/typescript"] --> MOON
  MOON --> WEB["lib/moon_web"]
  TEST["test/moon_web"] --> WEB
  CONF["config/config.exs"] --> WEB
```

## Essayer
```bash
git clone git@github.com:coingaming/moon.git
./run-locally-dev.sh
mix deps.get
mix test
mix moon.gen.component Form.SomethingAwesome
```

## Coût et pièges
Il faut Erlang, Elixir et Node, installés via asdf. L'import Figma demande un accès à un dépôt d'assets dont le droit de lecture est à solliciter.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque pour React ou pour du Python.
Le README est surtout un guide de contribution ; le dernier push date de plus d'un an.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utile seulement à une équipe Elixir, et l'activité semble ralentie.

