---
schema: 1
depot: apu52/Travel_Website
source_readme_sha: 857baa663ff14855
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: ignorer
---

# apu52/Travel_Website

> **Site vitrine de voyage** en HTML, CSS et JavaScript, support de contributions open source.

## Le problème
Les débutants cherchent un projet simple pour s'exercer aux pull requests. Ce site leur sert de terrain.

## Ce que ça fait vraiment
Des pages statiques présentent destinations, forfaits, galerie, contact et connexion, avec un service worker pour le hors ligne. Un petit backend Node expose des routes d'authentification et de voyages. L'essentiel du README explique comment contribuer.

## Comment c'est branché
```mermaid
flowchart TD
  index["index.html"] --> packs["packages.html"]
  packs --> pay["payment.html"]
  login["login/script.js"] --> routes["routes/v1"]
  server["backend/src/index.js"] --> routes
  routes --> ctrl["controllers"]
  ctrl --> models["models"]
```

## Essayer
```bash
git clone https://github.com/<your-github-username>/Travel_Website
cd Travel_Website
```

## Coût et pièges
Gratuit, sous MIT. Aucune procédure de lancement du backend n'est documentée.

## Ce que ce n'est pas
Ce n'est pas une plateforme de réservation exploitable : la sécurité de la connexion et du paiement n'est pas documentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : exercice de contribution web, sans rien à réutiliser pour la data ou l'IA.

