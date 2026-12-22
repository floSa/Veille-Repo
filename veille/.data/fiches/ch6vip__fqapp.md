---
schema: 1
depot: ch6vip/fqapp
source_readme_sha: 23b23a7512a3695a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# ch6vip/fqapp

> **Une application Android de lecture de romans, courtes séries et bandes dessinées.**

## Le problème
Lire et regarder ces contenus chinois sans compte ni paiement dans une seule application.

## Ce que ça fait vraiment
Récupère les contenus en direct depuis des interfaces tierces, sans serveur propre.
Lecture, écoute, vidéo et téléchargement hors ligne.
Mémorise la progression et sauvegarde favoris et historique.
Un noyau natif précompilé sert au déchiffrement.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> P["lib/pages"]
  P --> W["lib/widgets"]
  P --> S["lib/services"]
  S --> C["prebuilt/core"]
  C --> K["native/crypto_core"]
  S --> T["native/audio_tempo"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, sans compte. Le droit sur les contenus est douteux : usage d'étude selon le README, risques à ta charge.
Tout dépend de services amont qui peuvent changer.

## Ce que ce n'est pas
Ce n'est pas une source légale garantie de contenus, et il n'existe pas de version iOS publiée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, à cause du risque juridique sur les contenus et d'un noyau précompilé opaque.

