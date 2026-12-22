---
schema: 1
depot: jonashcroft/Nowify
source_readme_sha: 2765006cce3b676d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer, service tiers, Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, dernier commit ancien]
verdict: ignorer
---

# jonashcroft/Nowify

> **Page Vue affichant la piste Spotify en cours, pour écran de Raspberry Pi.**

## Le problème
Afficher le morceau écouté sur un écran dédié demande une authentification Spotify.

## Ce que ça fait vraiment
Interroge l'API Web Spotify avec jetons d'accès et de rafraîchissement.
Montre artiste, pochette et couleur de fond assortie.
Se déploie sur un hébergeur statique comme Netlify.

## Comment c'est branché
```mermaid
flowchart TD
  mn["src/main.js"] --> ap["src/App.vue"]
  ap --> au["Authorise.vue"]
  ap --> np["NowPlaying.vue"]
  env[".env.sample"] --> au
  np --> ut["utils.js"]
```

## Essayer
Aucune commande documentée : forker, relier à Netlify et renseigner les clés Spotify.

## Coût et pièges
Comptes GitHub, Netlify et Spotify requis ; le projet vise Node 14, désormais obsolète.
L'URI de redirection doit correspondre exactement.

## Ce que ce n'est pas
Pas un lecteur de musique.
L'auteur le présente comme un exercice d'apprentissage.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : gadget d'affichage vieillissant, sans apport data ou IA.

