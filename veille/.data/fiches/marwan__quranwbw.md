---
schema: 1
depot: marwan/quranwbw
source_readme_sha: ec4ef4b8317e0c08
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# marwan/quranwbw

> **Application SvelteKit** de lecture et d'écoute du Coran mot à mot, avec traductions et tafsir.

## Le problème
Étudier le texte mot à mot demande audio, translittération et morphologie au même endroit.

## Ce que ça fait vraiment
Sert des fichiers JSON pré-générés depuis un CDN, sans API à la demande pour les données principales.
Ajoute une recherche sémantique via Kalimat et des tafsir via une API externe.
Les routes chargent les vues et composants ; un service worker accompagne.

## Comment c'est branché
```mermaid
flowchart TD
  app["src/app.html"] --> rts["src/routes"]
  rts --> views["src/views"]
  views --> comp["src/components"]
  comp --> utils["src/utils"]
  comp --> data["src/data"]
  sw["service-worker.js"] --> app
```

## Essayer
```bash
npm install
npm run dev
npm run build
```

## Coût et pièges
Gratuit. Les données dépendent du CDN privé de l'auteur. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un jeu de données : il est servi à part.
Le développement est irrégulier.

## Alternatives
Aucune alternative nommée dans le README pour l'application ; QUL est cité pour obtenir des données.

## Pour toi
Ignorer : l'idée d'un JSON statique sur CDN est bonne mais connue.

