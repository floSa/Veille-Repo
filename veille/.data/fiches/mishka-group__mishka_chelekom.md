---
schema: 1
depot: mishka-group/mishka_chelekom
source_readme_sha: 8a5a4bdb222f70d7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# mishka-group/mishka_chelekom

> **Générateur de composants** d'interface Phoenix et LiveView, copiés directement dans le projet.

## Le problème
Écrire à la main les composants d'une application Phoenix est long, et une bibliothèque opaque limite la personnalisation.

## Ce que ça fait vraiment
Des tâches `mix` lisent des modèles stylés ou sans style et écrivent le code dans votre projet, avec couleurs, variantes et tailles choisies. Dépendance de développement uniquement ; Igniter facilite les mises à jour du code.

## Comment c'est branché
```mermaid
flowchart TD
  MIX["lib/mix"] --> APP["lib/mishka_chelekom.ex"]
  APP --> COMP["priv/components"]
  APP --> HEAD["priv/headless"]
  APP --> MOB["priv/mob"]
  RULES["usage-rules"] --> COMP
  TEST["test/mishka_chelekom"] --> APP
```

## Essayer
```bash
mix mishka.ui.gen.component alert --color info --variant default
mix mishka.ui.gen.components alert,accordion,chat
```

## Coût et pièges
Composants gratuits, support et gabarits complets payants. Exige Elixir, Phoenix et Tailwind. L'option `--global` remplace les composants de base de Phoenix.

## Ce que ce n'est pas
Ce n'est pas une dépendance d'exécution : le code généré vous appartient et vous le maintenez. La version affichée reste en 0.0.x.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf application Elixir : la pile Phoenix est marginale en data et IA.

