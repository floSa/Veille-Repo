---
schema: 1
depot: saasbook/hw-sinatra-saas-wordguesser
source_readme_sha: 6ff3552a196aa2f5
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# saasbook/hw-sinatra-saas-wordguesser

> **Devoir guidé** pour apprendre à créer une application SaaS avec Sinatra, destiné aux étudiants ESaaS.

## Le problème
Passer d'un programme local à un service web oblige à gérer l'état, les routes et le déploiement.
Ces notions s'apprennent mal sans exercice encadré.

## Ce que ça fait vraiment
Fournit un jeu de devinette de mots à compléter en Ruby, avec des tests RSpec déjà écrits.
On l'expose ensuite avec Sinatra, puis on le valide avec des scénarios Cucumber fournis.
Le jeu est enfin déployé sur Render.

## Comment c'est branché
```mermaid
flowchart TD
  RU["config.ru"] --> APP["app.rb routes"]
  APP --> GAME["lib/wordguesser_game.rb"]
  APP --> VW["views"]
  SPEC["spec/wordguesser_game_spec.rb"] --> GAME
  FEAT["features/guess.feature"] --> STEP["game_steps.rb"]
  STEP --> APP
```

## Essayer
Aucune commande documentée dans le README : il demande de forker le dépôt puis de cloner son fork.

## Coût et pièges
Ruby requis, ainsi qu'un compte GitHub et un hébergement Render. Le texte date de 2015, avec des retouches jusqu'en 2017.

## Ce que ce n'est pas
Ce n'est pas une application finie : le code est à compléter.
Ce n'est pas un cours Rails.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : exercice d'initiation web en Ruby, loin d'un profil data ou MLOps.

