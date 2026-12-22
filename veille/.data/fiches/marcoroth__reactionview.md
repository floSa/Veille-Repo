---
schema: 1
depot: marcoroth/reactionview
source_readme_sha: 2316abdcdd74a72b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# marcoroth/reactionview

> **Rend réactifs les templates HTML et ERB d'une application Rails existante.**

## Le problème
Ajouter de l'interactivité à Rails oblige souvent à maintenir une seconde copie de la page côté client.
Les erreurs de balisage ERB se repèrent mal.

## Ce que ça fait vraiment
Un template déclare un état détenu par le navigateur, le modifie par attribut HTML et laisse le contrôleur répondre.
S'appuie sur `Herb::Engine`, avec surcouches d'erreurs, outils de développement et instrumentation par balise.
Il combine un gem Ruby et un client JavaScript.

## Comment c'est branché
```mermaid
flowchart TD
  ENTRY["lib/reactionview.rb"] --> CORE["lib/reactionview - config.rb"]
  GEN["lib/generators"] --> CORE
  CORE --> JS["javascript/packages"]
  TESTS["test"] --> CORE
  GEMF["gemfiles"] --> TESTS
```

## Essayer
```bash
bundle add reactionview
bin/rails generate reactionview:install
```

## Coût et pièges
Gratuit ; exige Ruby 3.2 et Rails 7.0 au minimum.
Avec un bundler JavaScript, le paquet npm `reactionview` doit aussi être installé.

## Ce que ce n'est pas
Pas un framework front-end autonome : il n'a de sens que dans Rails.
Ne supprime pas le serveur : le contrôleur répond quand il le faut.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : ton profil data et IA travaille rarement en Rails.

